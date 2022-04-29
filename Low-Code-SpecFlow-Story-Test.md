# "Low Code" SpecFlow Story Test
## How the connection string is passed to the API application
### Connection string defined in appsettings.test.json
* In the StoryTest Project
* Should specify a different DB because StoryTest may start with blank DB
```
"ConnectionStrings": {
"DDDConnectionString": "Server=(localdb)\\ProjectModels;Database=StoryTest;Trusted_Connection=True;MultipleActiveResultSets=true"
}
```
### Create a MyWebApplicationFactory from WebApplicationFactory
* override the IHost to append a InMemoryCollection with new connection string
* this InMemoryCollection will take precedence when the API program.cs execute
```
WebAppFactory<Program> webApplicationFactory = new WebAppFactory<Program>(config);

public class WebAppFactory<T> : WebApplicationFactory<T> where T : class {
    IConfigurationRoot config;
    public MyWebApplicationFactory(IConfigurationRoot config) : base()
    {
        this.config = config;
    }
    protected override IHost CreateHost(IHostBuilder builder)
    {
        builder.ConfigureHostConfiguration(config =>
        {
            config.AddInMemoryCollection(new Dictionary<string, string> { 
                { "ConnectionStrings:DDDConnectionString", this.config.GetConnectionString("DDDConnectionString") }
            });
        });
        return base.CreateHost(builder);
    }
```
### Progarm.cs
* Since the class name 'Program' is missing in .NET6 minimal API, we need to artifically add one for Specflow to resolve the WebApplicationFactory<Program>
```
// Define class name 'Program' for Specflow to work
public partial class Program { }
```
* Since SpecFlow WebApplicationFactory doesn't support NTLM/Negotiate, use a seperate "SpecFlow" environment.
```
if (builder.Environment.IsEnvironment("SpecFlow"))
{
    builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer();
} else {
    builder.Services.AddAuthentication(NegotiateDefaults.AuthenticationScheme)
    .AddNegotiate();
}
```
## How to write "Low Code" SpecFlow?
### Support libraries using Generics and Reflection are developed for this purpose
* Hooks.cs
* TestHelper.cs (based on Joseph's work)
* CommonStepDefinitions.cs
* StepDefinitionBase.cs
### If you follow the Syntax, the common generic libraries can provide the code you need, unless you need some specific logics
### Introduction to the Syntax
* Must strickly follow the syntax to use the common library
### Initialization
* InitDB: will empty the DB (erase all data)
* Define Logon ID and Access Rights (Can change multiple times if required)
* Setup basic code tables
    * "Business.Department" must be the full name including namespace
    * if audit is "true", the library will call the entity's "Refresh" method passing LogonId and current datetime (To update create/update by and datetime)
    * Array Business.Department[] will be saved to Scenario variable "D1"
    * Note that Scenario variables will be cleared when starting a new Scenerio
```
Given InitDB
And I logon as "41776"
And have the following access codes
    | Field | Value |
    | 1     | AA01  |
    | 2     | AB01  |
    | 3     | AC01  |
And I have the "Business.Department" table with audit "true" save as "D1"
    | Name | Description | Manager |
    | CS   | CS          | Raymond |
    | PA   | PA          | Mimmi   |
```
### Select an Entity out of an array of Entities
* Continue with the above scenario, "D1" is an array of Departments
* Select a specific Department and save as Scenario variable "D2"
```
And DTO "D1" should contain a record save as "D2" that matches the following table
    | Field | Value |
    | Name  | CS    |
```
### Complex Objects: Date/Time and Parent Objects
* Special Values
    * <null> will set address to null
    * CURRENT_XXXXYZ..ZW where
        * XXXX is DATE or TIME for current DATE only or DATETIME
        * Y is + or - (must be present)
        * Z..Z is numeric (if current date/time, specify 0)
        * W is D/M/Y for DATE and H/M/S for TIME
* Parent Objects - Department
    * @{D2} where D2 is the name of the Scenario variable containing a Deparment obtained above
```
And I have the "Business.User" table with audit "true" save as "U0"
    | UserName | FirstName | LastName | Address | BirthDate        | CoefficientsSalary | Department |
    | Mary     | Mary      | Wong     | <null>  | CURRENT_DATE-30Y | 45.00              | @{D2}      |
    | 41776    | Tommy     | Leung    | KLN     | CURRENT_DATE-25Y | 55.50              | @{D2}      |
```
### Get from an API
* "users" is the API route
* 200 is the expected return (can expect 404 or 500)
* "Common.UserInfoDTO[]" is the full name including namespace. Can be a LIST - []
* "R9" is a Scenario variable that can be used in next statement
* Select one UserDTO from the array of UserDTO in "R9" and save as Scenario variable "R10"
```
When I get API "users?Search=Micl" with status code 200 and response DTO "Common.UserInfoDTO[]" save as "R9"
Then DTO "R9" should contain a record save as "R10" that matches the following table
    | Field          | Value |
    | UserName       | Micl  |
    | DepartmentName | IT    |
```
### Define an API Request
* "Common.AddUserRequest" must be the full name including namespace
* Note UserDTO is an object with value set from Scenario variable "R10"
* "U1" is a Scenario variable name that can be used later
```
Given I have the following "Common.AddPayslipRequest" DTO save as "P1"
        | Field       | Value           |
        | date        | CURRENT_DATE-5M |
        | workingDays | 10              |
        | bonus       | 100             |
        | isPaid      | true            |
        | UserDTO     | @{R10}          |
```
### Post a Request to an API
* "users/AddPayslip" is the API's route
* 200 is the expected return (can expect 404 or 500)
* the API HTTP Response is stored as "R3", which is a Scenario variable that can be used later
```
When I post DTO "P1" to API "users/AddPayslip" with status code 200 and response save as "R3"
```
### Get the DTO inside an API HTTP Response
* "R3" is the SpecFlow variable created above
* "Common.AddPayslipResponse" must be the DTO full name including namespace
* The DTO is stored in "R3DTO", which is a Scenario variable to be used later
```
Then Response "R3" contains the "Common.AddPayslipResponse" DTO save as "R3DTO"
```
### Assert the content of a DTO
* "R3DTO" is the Scenario variable defined above
* Just assert the field you want. No need to assert all the fields
```
And DTO "R3DTO" matches the following table
    | Field          | Value           |
    | TotalSalary    | 75100           |
    | LetterSentDate | CURRENT_DATE+0D |
```

