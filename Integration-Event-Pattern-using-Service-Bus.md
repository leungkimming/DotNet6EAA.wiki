# Integration Event Pattern using Service Bus
## References
* https://docs.microsoft.com/en-us/dotnet/architecture/microservices/multi-container-microservice-net-applications/integration-event-based-microservice-communications
## Introduction
* To be micro-service friendly, large monolitic applications will be broken down to smaller micro-services, efficiently communicating among themselves thru events and commands
## Service Bus Product Selection
* Microsoft's demo is using RabbitMQ but it recomments a few robust Service Bus platforms for production use:
    * Azure Service Bus - Cloud base, no on-premises
    * MassTransit - Open Source without commercial support (https://masstransit-project.com/)
    * Brighter - Open Source without commercial support (https://www.goparamore.io/)
    * NServiceBus - Commerical product with demo version. (https://particular.net/nservicebus)
* Hence, NServiceBus is selected in this template project
* NServiceBus has monitoring, retry, recoverability, Scalable, testable, performance matrix, and more...
## NServiceBus Basics
* https://docs.particular.net/platform/ 
![img](./images/architecture.PNG)
* It is a truely distributed design suitable for micro-service implementation
* Each Applicaiton (or Micro-service) contains its own NServiceBus Engine. As long as the SQL is working, they can still send and receive messages even if all interfacing applications are out of service
* Each NServiceBus Engine can have one or more Endpoints (more Endpoints allow concurrency)
* Each Endpoint can implement one or more Message "Send" or Message "Receive" handles
* There is <b>NO</b> direct communication between Applications
* Each NServiceBus Engine uses its pool account to connect to SQL Server DB to send/receive messages
## Relationship with BizTalk
* Reference: https://docs.particular.net/nservicebus/architecture/
* They are complementary to each other
* BizTalk is a centralized Broker architecture connecting existing systems and legacy applications such as SAP
* NServiceBus would handle the communication between the high-level business services
![img](./images/BizTalk.PNG)
## Basic Operation
* Publish and Subscribe Events (Events don't need defined targets)
* Send and Handle Commands (Commands require defined targets)
![img](./images/CommandEvent.PNG)
* Saga pattern - long running workflows
![img](./images/saga.PNG)
## Quick Start Tutorial:
* https://docs.particular.net/tutorials/quickstart/tutorial-extending-the-system
* https://docs.particular.net/tutorials/nservicebus-sagas/1-saga-basics/
## Steps to Enable NServiceBus in project template
```diff
- Warning! NServiceBus requires Commercial License
- Hence, all related codes are commented out
- Follow below steps to enable NServiceBus for evaluation
- For production use, raise a request to acquire a valid Commercial License
```
* In the solution file, uncomment the 4 projects X1.Messages, X2.Banking, X3.Finance & X4.Platform
* In P1.API.csproj, uncomment the whole ItemGroup related to NServiceBus
* In P2.Service.csproj, uncomment the whole ItemGroup related to NServiceBus
* In Program.cs, uncomment the 2 using statements and builder.Host.UseNServiceBus
* In PayslipDebitedHandler.cs, uncomment all lines
* In OnPayslipAddedDomainEventHandler.cs, comment all lines
* In OnPayslipAddedDomainEventHandler_bus.cs, uncomment all lines
* Configure startup project to multiple: API, Banking, Finance & Platform
## Demo Scenario of the project template
* Refer to the Domain-Event-Pattern wiki, A Payslip is added in the Business Layer and a OnPayslipAddedDomainEvent is raised. MediatR dispatch the event to the OnPayslipAddedDomainEventHandler in the Service Layer
* The Event Handler publish a PayslipIssue event to NServiceBus (The X4.Platform)
* The Finance App (X3.Finance) and Banking App (X2.Banking) both subscribed to the PayslipIssued Event. Other App can also subscribe to this event and no need to change the publisher
* The Banking App then send a BankTransferred Command to the Finance App
* The Finance App, after receiving both the PayslipIssued and BankTransferred Event/Command, send the PayslipDebited Command back to the Demo App
* The Demo App, after receiving the PayslipDebited Command, sent out the letter to User and update the letter content & letter send date in the Payslip record in DB<br>
![img](./images/saga.drawio.png)
* When Run, it will start up 4 Apps
    * 1. The Demo Blazor WASM UI
    * 2. NServerBus Demo Platform Console App, containing a web server for monitoring
    * 3. Banking Console App simulation
    * 4. Finance Console App simulation
## Coding
### Create a X1.Messages project containing 1 Event and 2 Commands
```
    public class BankTranferred : ICommand
    {
        public int UserId { get; set; }
        public DateTime PayslipDate { get; set; }
        public decimal Amount { get; set; }

    }
        public class PayslipDebited : ICommand
    {
        public int UserId { get; set; }
        public DateTime PayslipDate { get; set; }
        public decimal Amount { get; set; }
        public string letter { get; set; }
    }
        public class PayslipIssued : IEvent
    {
        public int UserId { get; set; }
        public DateTime PayslipDate { get; set; }
        public decimal Amount { get; set; }
        public string letter { get; set; }

    }
```
### NServiceBus X4.Platform Demo 
* whole project folder provided by the NServiceBus vendor Particular Software
* Comment the Particular.PlatformLauncher.Launch(); statement in program.cs if you run out of memory. It will not launch the monitoring web site
### API project
* Add NServiceBus nuget
* in program.cs, inject NServiceBus components
* Note that unique an endpoint name is defined for all NServiceBus components. e.g. "API"
```
builder.Host.UseNServiceBus(context =>
{
    var endpointConfiguration = new EndpointConfiguration("API");
    endpointConfiguration.UseTransport<LearningTransport>();
    endpointConfiguration.SendFailedMessagesTo("error");
    endpointConfiguration.AuditProcessedMessagesTo("audit");
    endpointConfiguration.SendHeartbeatTo("Particular.ServiceControl");
    var metrics = endpointConfiguration.EnableMetrics();
    metrics.SendMetricDataToServiceControl("Particular.Monitoring", TimeSpan.FromMilliseconds(500));
    return endpointConfiguration;

});
```
### Service project
* Reference the Messages project
* Nuget NServiceBus, NServiceBus.Extensions.Hosting, NServiceBus.Heartbeat, NServiceBus.Metrics.ServiceControl
* OnPayslipAddedDomainEventHandler
* This Event Handler handles the OnPayslipAddedDomainEvent dispatched by MediatR
* Prepare the PayslipIssued Event data and Publish it to NServiceBus
```
public async Task Handle(OnPayslipAddedDomainEvent notification, CancellationToken cancellationToken)
{
    var Event = new PayslipIssued
    { 
        UserId = notification.Payslip.UserId,
        PayslipDate = notification.Payslip.Date,
        Amount = notification.Payslip.TotalSalary,
        letter = $"To: {notification.Payslip.User.Address} \n"
        + $"Dear {notification.Payslip.User.UserName} \n"
        + $"Your Salary, amount to {notification.Payslip.TotalSalary} "
        + $" was debited to your bank on { notification.Payslip.PaymentDate }.\n"
};

    // Send the command
    await _messageSession.Publish(Event);

    _log.LogInformation($"Payslip Issued, UserId = {Event.UserId}, " +
        $"Date {Event.PayslipDate}, " +
        $"Amount {Event.Amount} to Finance and Bank");
}
```
### Banking App
* Subscribed to the PayslipIssued Event
* When receive, ask you to press Enter to simulate bank transfer
* Then, prepare the BankTranferred Command and Sent to Finance
```
public Task Handle(PayslipIssued message, IMessageHandlerContext context)
{
    log.Info($"Received PayslipIssued, UserId = {message.UserId}, " +
        $"Date {message.PayslipDate}, " +
        $"Amount {message.Amount}. " +
        $"Press Enter if bank transfer completed...");
    Console.ReadLine();

    var bankTranferred = new BankTranferred
    {
        UserId = message.UserId,
        PayslipDate = message.PayslipDate,
        Amount = message.Amount
    };
    return context.Send("Finance", bankTranferred);
}
```
### Finance App
* It implements the Saga pattern
* First, define the Saga data storage
```
public class PayslipPolicyData : ContainSagaData
{
    // Saga key to correlate the PayslipIssued and PayslipDebited
    public string UserPayDate { get; set; }

    // UserId, PayslipDate, letter, Amount are for subsequent processing
    public int UserId { get; set; }
    public DateTime PayslipDate { get; set; }
    public string letter { get; set; }
    public decimal Amount { get; set; }

    // Two booleans are to indicate when both PayslipIssued and PayslipDebited are received
    public bool IsPayslipIssued { get; set; }
    public bool IsPayslipDebited { get; set; }
}
```
* Defines the Saga Policy (logic)
* Subscribe to both PayslipIssued and PayslipDebited
* Both can start Saga to simulate random order messaging
* When receive, upate to Saga Data storage
```
public Task Handle(PayslipIssued message, IMessageHandlerContext context)
{
    log.Info($"Received Payslip Issue, UserId = {message.UserId}, " +
        $"Date {message.PayslipDate}, " +
        $"Amount {message.Amount}. ");
    Data.IsPayslipIssued = true;
    Data.UserId = message.UserId;
    Data.PayslipDate = message.PayslipDate;
    Data.Amount = message.Amount;
    Data.letter = message.letter;
    return ProcessOrder(context);
}
public Task Handle(BankTranferred message, IMessageHandlerContext context)
{
    log.Info($"Received Bank Transferred, UserId = {message.UserId}, " +
        $"Date {message.PayslipDate}, " +
        $"Amount {message.Amount}. ");
    Data.IsPayslipDebited = true;
    return ProcessOrder(context);
}
```
* Saga key matching (multi-keys)
```
protected override void ConfigureHowToFindSaga(SagaPropertyMapper<PayslipPolicyData> mapper)
{
    mapper.MapSaga(sagaData => sagaData.UserPayDate)
        .ToMessage<BankTranferred>(message => $"{message.UserId}_{message.PayslipDate}")
        .ToMessage<PayslipIssued>(message => $"{message.UserId}_{message.PayslipDate}");
}
```
* Complete the Saga by sending the PayslipDebited Command to API (the demo App)
* The PayslipDebited Command contain all Saga Data for updating DB
```
private async Task ProcessOrder(IMessageHandlerContext context)
{
    if (Data.IsPayslipIssued && Data.IsPayslipDebited)
    {
        await context.Send("API", new PayslipDebited()
        {
            UserId = Data.UserId,
            PayslipDate = Data.PayslipDate,
            Amount = Data.Amount,
            letter = Data.letter
        });
        MarkAsComplete();
    }
}
```
## Service
* Subscribe the PayslipDebited command
* Use the Command Data to get the user and all Payslips
* Call the user's business method to update the Payslip's letter content and letter sent date
```
public async Task Handle(PayslipDebited message, IMessageHandlerContext context)
{
    log.Info($"Received PayslipDebited, UserId = {message.UserId}, " +
        $"Date {message.PayslipDate}, " +
        $"Amount {message.Amount}. ");

    //await sendLetterService(letter);

    var repository = _unitOfWork.UserRepository();
    var user = await repository.GetAsyncWithPayslip(_ => _.Id == message.UserId);
    if (user != null)
    {
        user.SendPayslipLetter(message.PayslipDate, message.letter);

        await _unitOfWork.SaveChangesAsync();
    }
    return;
}
```
## Send and Callback
* https://docs.particular.net/nservicebus/messaging/callbacks
```
var message = new Message();
var response = await endpoint.Request<ResponseMessage>(message)
    .ConfigureAwait(false);
log.Info($"Callback received with response:{response.Property}");

public class Handler :
    IHandleMessages<Message>
{
    public Task Handle(Message message, IMessageHandlerContext context)
    {
        var responseMessage = new ResponseMessage
        {
            Property = "PropertyValue"
        };
        return context.Reply(responseMessage);
    }
}
```
## Consistency
### Unit of Work, Two Phase Commit & Eventual Consistency
* Unit of Work & Two Phases Commit is not suitable for long living workflow among multiple systems with isolated DB
* Eventual Consistence is suitable for workflow transactions.
* NService Bus has the "Outbox" feature, using Two Phases Commit to guarantee that each message is processed once and only once
```
var transport = endpointConfiguration.UseTransport<SqlServerTransport>();
transport.ConnectionString("connectionString");

var outboxSettings = endpointConfiguration.EnableOutbox();

outboxSettings.UseTransactionScope();
// or
outboxSettings.UsePessimisticConcurrencyControl();
// or
outboxSettings.UseTransactionScope(IsolationLevel.RepeatableRead);
// or
outboxSettings.TransactionIsolationLevel(System.Data.IsolationLevel.RepeatableRead);
```
* https://docs.particular.net/nservicebus/outbox/
* https://docs.particular.net/persistence/sql/outbox
## Security
### Security per DB instance (per Connection String)
* Referring to the NServiceBus Architecture above, there is NO direct communication between Applications
* Each NServiceBus Engine uses its pool account to connect to SQL Server DB to send/receive messages
* Hence, NServiceBus solely relies on SQL Server authentication/authorization
* E.g. We can create 2 isolated NServiceBus Architectures
* Applications #1, #3 & #5 share a SQL DB while Applications #2 & #4 share another SQL DB
* Applications #1, #3 & #5 cannot exchange messages with Applications #2 & #4
* In this case, Operation will need to manage 2 independent NServiceBus Monitoring services
* Needless to mention that Develope, UAT, Production SQL DB networks are completely isolated
### Security per message queue
* Normally, there should be ONE single NServiceBus architecture in Production and use fine-grained access control on message queues
* Each endpoint should use a dedicated IIS Pool Account/Batch AD account with SELECT and DELETE permissions on its input queue tables and INSERT permission on input queue tables of endpoints it sends messages to.
* Each endpoint should also have permissions to insert rows to audit and error queue tables.
* Multi-schema configuration can be used to manage fine-grained access control to various database objects used by the endpoint, including its queue tables.
* To deploy an App to production, we need to grant access rights to SQL message queues (SQL tables)
* References: https://docs.particular.net/transports/sql/
### Message Authorization
* Sender and Receiver can agree upon the authorization and validation of message contents
* It is no difference from file based interfacing between systems
* You might process some records but reject some records
* Applying message annotation validation: https://github.com/NServiceBusExtensions/NServiceBus.Validation
### Securing access to the NServiceBus Monitoring
* https://docs.particular.net/servicecontrol/securing-servicecontrol
### Securing the underlying Persistence and Transport (if SQL Server is chosen)
* https://docs.microsoft.com/en-us/previous-versions/dotnet/framework/data/adonet/sql/overview-of-sql-server-security
* https://docs.microsoft.com/en-us/sql/relational-databases/security/encryption/sql-server-encryption?view=sql-server-ver15
### Securing Messages via Encryption
* In case a message contains confidential data, we can implement encryption as an additional security control 
* Message Property Encryption https://docs.particular.net/nservicebus/security/property-encryption
* Message Body Encryption https://docs.particular.net/nservicebus/security/body-encryption
* Generate secret key https://docs.particular.net/nservicebus/security/generating-encryption-keys
```
using (var rijndael = System.Security.Cryptography.Rijndael.Create())
{
    rijndael.GenerateKey();
    var key = Convert.ToBase64String(rijndael.Key);
    Console.WriteLine(key);
}
```
* Related references
    * https://blog.hildenco.com/2017/09/adding-generic-security-validation-to.html
    * https://www.bradjolicoeur.com/Article/nsb-features-message-encryption
## Best Practices
* https://docs.particular.net/nservicebus/best-practices
## Monitoring Samples of this Template Project
* Endpoint Heartbeat<br>
![img](./images/N1.PNG)
* Manage Endpoints<br>
![img](./images/N2.PNG)
* Serviec Pulse<br>
![img](./images/N3.PNG)
* Failed Messages & Retry<br>
![img](./images/N4.PNG)
* Failed Message StackTrace<br>
![img](./images/N5.PNG)
* Failed Message Body<br>
![img](./images/N6.PNG)
* Service Insight Flow Diagram<br>
![img](./images/N7.PNG)
* Service Insight Sequence Diagram<br>
![img](./images/N8.PNG)
* Service Insight Saga Diagram<br>
![img](./images/N9.PNG)
## Advance topics
* Message Mutators (manipulate message in the pipeline) https://docs.particular.net/samples/messagemutators/
* Pipeline Extension: https://docs.particular.net/nservicebus/pipeline/
* https://dahan30.rssing.com/chan-11340421/all_p1.html
* https://social.technet.microsoft.com/wiki/contents/articles/20096.integration-product-options-on-the-microsoft-platform.aspx
