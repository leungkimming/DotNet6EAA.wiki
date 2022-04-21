# Concurrency Control
* Same as .net framework 4.8, Concurrency Control is by Optimistic Locking.
## Define Custom Exceptions
```
public class RecordVersionException : Exception {
    public RecordVersionException()
        : base("Someone Changed the Record. Please retry!")
    {
    }
}
```
## Add to Global Error Handling
```
 case RecordVersionException ex:
    _logger.LogWarning(102, ex.Message);
    _statusCode = (int)HttpStatusCode.BadRequest;
    _message = ex.Message;
    break;
```
## Add Record Version to Business Entity base class with common update/create by fields
```
public abstract class BaseEntity<TKey> : RootEntity {

    public TKey Id { get; set; }
    public byte[] RowVersion { get; set; }
    public string CreateBy { get; set; }
    public string UpdateBy { get; set; }
    public DateTime CreateTime { get; set; }
    public DateTime UpdateTime { get; set; }
    public virtual void Refresh(string currentLoginID, DateTime now) {
        if (this.CreateTime == DateTime.MinValue) {
            this.CreateBy = currentLoginID;
            this.CreateTime = now;
        }

        this.UpdateBy = currentLoginID;
        this.UpdateTime = now;
    }

}
```
* The above should be applied to Entities of CURD type table maintenance and DDD Domain Aggregrate Root entities
* For Entities inside DDD Domain Aggregrate Root, they should inherit from InternalEntity because Concurrency is managed by root entities.
```
public abstract class InternalEntity<TKey> : RootEntity {

    public TKey Id { get; set; }
}
```
## Define the record verison in EFContext
```
protected override void OnModelCreating(ModelBuilder modelBuilder) {
...
    modelBuilder.Entity<Department>().Property(p => p.RowVersion).IsRowVersion();
    modelBuilder.Entity<User>().Property(p => p.RowVersion).IsRowVersion();

```
* EF will generate the correct SQL field type for record version during Migration
```
CREATE TABLE [dbo].[Users] (
    [Id]                 INT            IDENTITY (1, 1) NOT NULL,
    [UserName]           NVARCHAR (450) NOT NULL,
    [FirstName]          NVARCHAR (MAX) NOT NULL,
    [LastName]           NVARCHAR (MAX) NOT NULL,
    [Address]            NVARCHAR (MAX) NOT NULL,
    [BirthDate]          DATETIME2 (7)  NULL,
    [DepartmentId]       INT            NOT NULL,
    [CoefficientsSalary] REAL           NOT NULL,
    [DepartmentId1]      SMALLINT       NOT NULL,
    [RowVersion]         ROWVERSION     NOT NULL,
    CONSTRAINT [PK_Users] PRIMARY KEY CLUSTERED ([Id] ASC),
    CONSTRAINT [FK_Users_Departments_DepartmentId1] FOREIGN KEY ([DepartmentId1]) REFERENCES [dbo].[Departments] ([Id]) ON DELETE CASCADE
);
```
## Add Record Version to DTO base class
```
public class DTObase
{
    public byte[]? RowVersion { get; set; }
    public DTObase()
    {
        RowVersion = null;
    }
}
```
## Detect Concurrency Exception in Service
* The client should return the original DTO with old record version back to the update API
* The service should compare the original DTO's record version with that of the record from DB
```
public async Task<AddPayslipResponse> AddUserPayslipAsync(AddPayslipRequest model) {
    var repository = UnitOfWork.UserRepository();
    var user = await repository.GetAsyncWithPayslip(_ => _.Id == model.UserDTO.Id);
    if (user != null) {
        if (StructuralComparisons.StructuralComparer
                .Compare(user.RowVersion, model.UserDTO.RowVersion) != 0) {
            throw new RecordVersionException();
        }
```

