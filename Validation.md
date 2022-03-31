# Validation
* We should adopt the Zero-Trust Security Principle
* Each layer should have its own validation and should not trust data from other layers and users
## Validation in Client UI
* Client should implement cosmatic validation, such as type, range and null
* Client should not implement business rule validation, unless using a library shared between Client and Backend. Otherwise, UI and backend rules will later become out of sync
* Define DTO for API Request and apply Annotation validations
```
public class AddPayslipRequest
{
    [Required(ErrorMessage = "Date is mandatory")]
    [DataType(DataType.Date)]
    public DateTime? Date { get; set; }

    [Required]
    public int? UserId { get; set; }

    [Required(ErrorMessage = "Working days is mandatory")]
    [Range(1, 31, ErrorMessage = "Working days must be between 1 to 31")]
    public float? WorkingDays { get; set; }

    [Range(0.0, 10000.00, ErrorMessage = "The field {0} must be greater than {1}.")]
    public decimal Bonus { get; set; }

    [Required(ErrorMessage = "Is paid flag is mandatory")]
    public bool? IsPaid { get; set; }

    [Required]
    [StringLength(100)]
    public string Description { get; set; } = null!;
}
```
* Blazor example
```
<EditForm OnValidSubmit="@Send"
          Model = "@_newpayslip">
    <DataAnnotationsValidator />
    <h1>Add Payslip</h1>
    <hr />
    <ValidationSummary />
    <table class="table">
    <tbody>
        <tr>
            <td>Date:</td>
            <td><InputDate @bind-Value="_newpayslip.Date" /></td>
        </tr>
        <tr>
            <td>WorkingDays:</td>
            <td><input @bind="_newpayslip.WorkingDays" /></td>
        </tr>
...
    </tbody>
</table>
</EditForm>
```
* Custom Validation Attribute
```
public class CustomValidator : ValidationAttribute
{
    protected override ValidationResult IsValid(object value, 
        ValidationContext validationContext)
    {
        ...

        return new ValidationResult("Validation message to user.",
            new[] { validationContext.MemberName });
    }
}

// use in DTO
public class UserModel
{
    [CustomValidator("{0} is invalid")]
    [Required(AllowEmptyStrings =false,ErrorMessage ="{0} is required")]
    public string PhoneNumber { get; set; }
}
```
* CustomValidation
```
<EditForm Model="@starship" OnValidSubmit="@HandleValidSubmit">
    <CustomValidation @ref="customValidation" />
    <ValidationSummary />
...
@code {
    private CustomValidation? customValidation;
    private Starship starship = new() { ProductionDate = DateTime.UtcNow };

    private void HandleValidSubmit()
    {
        customValidation?.ClearErrors();
...
```
## Validation in API
```
public async Task<ActionResult<Employee>> CreateEmployee(Employee employee)
{
    ...
        if(emp != null)
        {
            ModelState.AddModelError("email", "Employee email must be provided");
            return BadRequest(ModelState);
        }
```
## Validation in Service Layer
* Refer to Global Exception Handling wiki
```
public async Task<AddUserResponse> AddNewAsync(AddUserRequest model)
{
    _logger.LogWarning(2000, "Add " + model.UserName);
    var repository = UnitOfWork.AsyncRepository<User>();
    var checkuser = await repository.GetAsync(x => x.UserName == model.UserName);
    if (checkuser != null)
    {
        throw new UserAlreadyExistException(model.UserName);
    }
```
## Validation in Business Domain Layer
* This layer captures the most important and critical Business Validation Logics
```
    public class Payslip : BaseEntity<int>
    {
        public Payslip(int userId
            , DateTime date
            , float workingDays
            , decimal bonus) {
            UserId = userId;
            Date = date;
            WorkingDays = workingDays;
            Bonus = bonus;
        }

        public DateTime Date { get; private set; }
        public float WorkingDays { get; private set; }
        public int UserId { get; private set; }
        public decimal Bonus { get; private set; }
        public bool IsPaid { get; private set; }
        public DateTime? PaymentDate { get; private set; }

        public void Pay(float coefficientsSalary) {
            if (IsPaid)
                throw new Exception("This Payslip has been paid.");
            IsPaid = true;
            PaymentDate = DateTime.Now;
        }
```
