# DDD Rich Domain Driven Design
* The core idea of DDD is to distil the application's domain knowledge and keep it inside a clean & technology-neutral Business Layer.
* There should be no technical jargons inside this Business layer, with properties and methods naming conform to the domain's ubiquitous language 
* This project template contain an simple and naive example to illustrate how to construct this business layer
## Only the Core portion of an application belongs to DDD
* Most of the Entities, Repositories, functions are housekeeping or supportive in nature, such as code table, access rights, audit listing, etc
* You have to carefully distil TRUE Domain Knowledge and put them inside the Business Layer
## Aggregate Root
* DDD discourages one CRUD per Repository per Entity and perform all CURD logics in Services/Handlers. This will end up with an Anemic Domain Model - like WASM byte code that runs correctly but without human understandable meaning
* The Business Layer is design around bounded-contexts with an Aggregate Root as the single entry point to each bounded-context
* Only Aggregate roots require auditing (create/update by datetime) and concurrency control
![img](./images/DDD1.png)
[[images/DDD1.png]]
* This template has only one bounded-context and "User.Aggregate" is the Aggregate Root of the bounded-context
* I have to reiterate that this is an simple and naive example just to illustrate what can be inside an Aggregate Root
    * It contains all properties of User because it is an partial class of User
    * Join Department may have specific domain meanings
    * Issue Payslip seems to be a core business of this bounded-context
    * Payslip's Calculate Pay method may contain important payroll logics
    * On Payslip Issued may affect other bounded-contexts, such as Finance. Hence, a Domain Event is created. Please refer to the Domain Event wiki for details
    * Sending Payslip Letters may be triggered by other bounded-contexts' domain events, such as Admin.
```
namespace Business {
    public partial class User : IAggregateRoot {
        public User(string userName
...

        public void JoinDepartment(Department department) {
            Department = department;
        }

        public Payslip IssuePayslip(DateTime date
...
            ) {
            var exist = PaySlips.Any(_ => _.Date.Month == date.Month && _.Date.Year == date.Year);
            if (exist)
                throw new PayslipMonthAlreadyExistException(date.Month);

            var payslip = new Payslip(this.Id, date, workingDays, bonus);
            if (isPaid) {
                payslip.CalculatePay(this.CoefficientsSalary);
            }

            PaySlips.Add(payslip);

            if (isPaid && Address != null && payslip.TotalSalary > 0) {
                var addEvent = new OnPayslipIssuedDomainEvent() {
                    Payslip = payslip
                };
                AddEvent(addEvent);
            }
            return payslip;
        }

        public void SendPayslipLetter(DateTime payslipDate, string letter) {
            Payslip? ps = PaySlips.FirstOrDefault(_ => _.Date == payslipDate.Date);
            if (ps != null) {
                ps.UpdateLetterSent(letter);
            }
        }
    }
}
```
## Unit Testing
* Developers should write exhaustive unit tests on Aggregate Roots for all viable, exceptional and boundary conditions
* Each test should be linked to a specific Business Requirement

