# CQRS Pattern - Query
* Command Query Request Segregation (CQRS) is to separate the handling of Update Command and Read-only Queries
* (Command) writes execute transactions that must be compliant with the domain logic thru DDD domain layer
* Queries, on the other hand, are idempotent and can be segregated from the domain rules, using a light-weight Object Relational Mapper (ORM) like Dapper to handle queries in a straightforward and performant way
* Microsoft Reference: https://docs.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/cqrs-microservice-reads
* Pictures extracted from the Microsoft Document.
## CQRS - Command Design
* It is the API > Controller > Service > Data > Business layers design we are developing
* Update commands need to comply with DDD Domain rules using EntityFramework ORM
!(/images/simplified-cqrs-ddd-microservice.png) 
## CQRS - Query Design
![img](./images/simple-approach-cqrs-queries.png)
* Query request from API Controller will skip the Servie & Business layers and diretly handle by Data layer, using not EF but a light-weight Dapper ORM
* User want to have a summary of payments of workers that work more than x days
* It is not efficient using DDD domain model, as we need to scan thru payslips, filter out those with working days more than x days. Then, obtain the payslip's user name and department
* Using CQRS Query is a better choice
### In Data
* add Nuget Dapper & System.Data.SqlClient
* CQRS - Query will use Dapper instead of EF
* create a Query folder
* Create IPaymentQuery interface
```
public interface IPaymentQuery
{
    Task<IEnumerable<PaymentSummary>> GetPaymentOfFrequentWorkersAsync(int days);
}
```
* Create PaymentViewModel directly for UI layer
```
public record PaymentSummary
{
    public string UserName { get;  set; }
    public string FirstName { get;  set; }
    public string LastName { get;  set; }
    public int DepartmentId { get;  set; }
    public string Department { get;  set; }
    public List<Payment> Payments { get;  set; }
}

public record Payment
{
    public DateTime PaymentDate { get;  set; }
    public decimal TotalSalary { get;  set; }
    public float WorkingDays { get; set; }
}
```
* Implement the PaymentQuery
* List all Paysips with working days more than x days JOIN Users and Departments. 
```
public async Task<IEnumerable<PaymentSummary>> GetPaymentOfFrequentWorkersAsync(int days)
{
    using (var connection = new SqlConnection(_connectionString))
    {
        connection.Open();

        var result = await connection.QueryAsync<dynamic>(
            @"select p.[Date], p.[TotalSalary], p.[WorkingDays],
            u.[UserName], u.[FirstName], u.[LastName], d.[Description]
            FROM [dbo].[PaySlips] p
            LEFT JOIN [dbo].[Users] u ON u.Id = p.UserId
            LEFT JOIN [dbo].[Departments] d ON u.DepartmentId1 = d.Id
            WHERE p.WorkingDays > @days
            ORDER BY u.[UserName], p.[Date]", new { days }
            );

        return MapOrderItems(result);
    }
}
private List<PaymentSummary> MapOrderItems(dynamic result)
{
    List<PaymentSummary> Summary = new List<PaymentSummary>();
...
    return Summary;
}
```
### Using autofac register PaymentQuery
```
builder.RegisterType<PaymentQuery>().As<IPaymentQuery>();
```
### Create a API controller calling PaymentQuery
```
[HttpGet ("GetPaymentStat")]
[AccessCodeAuthorize("AA01")]
[ProducesResponseType(typeof(IEnumerable<PaymentSummary>), (int)HttpStatusCode.OK)]
public async Task<ActionResult<IEnumerable<PaymentSummary>>> GetPaymentOfFrequentWorkers(int days)
{
    var paymentSummary = await _paymentQuery.GetPaymentOfFrequentWorkersAsync(days);

    return Ok(paymentSummary);
}
```
### Sample result JSON from API
```
[
  {
    "userName": "Kate",
    "firstName": "Yeung",
    "lastName": "Lin Ling",
    "departmentId": 0,
    "department": null,
    "payments": [
      {
        "paymentDate": "2022-01-05T00:00:00",
        "totalSalary": 60120,
        "workingDays": 12
      },
      {
        "paymentDate": "2022-02-02T00:00:00",
        "totalSalary": 150000,
        "workingDays": 30
      },
      {
        "paymentDate": "2022-03-01T00:00:00",
        "totalSalary": 60455,
        "workingDays": 12
      }
    ]
  },
  {
    "userName": "Mary",
    "firstName": "Ng",
    "lastName": "fong lang",
    "departmentId": 0,
    "department": null,
    "payments": [
      {
        "paymentDate": "2022-03-01T00:00:00",
        "totalSalary": 9790,
        "workingDays": 15
      }
    ]
  }
]
```
## CQRS - Report Design
* Please visit the Telerik Reporting wiki



