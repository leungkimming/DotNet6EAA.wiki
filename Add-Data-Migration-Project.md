# Add Data Migration Project
## Migration does not like generic root inherit from non-generic virtual root itself
* rename RootEntity for MediatR (created a Payslip Domain event example)
* Separate the RootEntity for EF to ignore
```
public abstract class RootEntity {
  protected RootEntity() {
     _events = new List<BaseDomainEvent>();
  }

protected override void OnModelCreating(ModelBuilder modelBuilder) {
  modelBuilder.Ignore<RootEntity>().Ignore<BaseDomainEvent>();
``` 
## Create 7.Migrator project
* Add project reference to Data project
* in API Add project reference to the newly created migrator project
* in autoFac RegisterModules.cs, specify the migration asssembly as the newly created migrator project
``` 
builder.Register(c => {
    var options = new DbContextOptionsBuilder<EFContext>();
    options.UseLoggerFactory(c.Resolve<ILoggerFactory>()).EnableSensitiveDataLogging();
    options.UseSqlServer(_dbconstr, b => b.MigrationsAssembly("P7.Migrator"));
    return options.Options;
}).InstancePerLifetimeScope();

``` 
## Create migration and update SQL DB
* cd DOS to current folder "Migrator"
* Create first migration:<br>dotnet ef migrations add initial --startup-project ..\API\P1.API.csproj
* Create DB: <br>dotnet ef database update  --startup-project ..\API\P1.API.csproj
* Note the .cs migration files created under the Migrator\Migration folder

### More EF Migration commmands
* dotnet ef migrations remove --context Data.EF.EFContext --startup-project ..\API\P1.API.csproj
* dotnet ef migrations script --context Data.EF.EFContext --startup-project ..\API\P1.API.csproj --output Migrations\script.sql
