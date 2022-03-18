# Domain Event Pattern
* Microsoft Reference: https://docs.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/domain-events-design-implementation
* source code reference: https://github.com/dotnet-architecture/eShopOnContainers/tree/dev/src/Services/Ordering
* Very often, when performing business logics inside the business layer, there are some side-effects. For example, when paying an employee special bonus in the HR aggregate, we may have to trigger some functions in the finance aggregate or trigger some external service to print the payslip. Below are some diagrams from the Microsoft reference.
[[/images/domain-model-ordering-microservice.png]] 
[[/images/aggregate-domain-event-handlers.png]] 
[[/images/domain-event-dispatcher.png]] 

* Install MediatR to the business layer. Business layer only depends on MediatR and Common.
## Business Layer
### Define a MediatR BaseDomainEvent
```
using MediatR;
namespace Business.Base
{
    public abstract class BaseDomainEvent : INotification
    {
        public BaseDomainEvent()
        {
            EventId = Guid.NewGuid();
            CreatedOn = DateTime.UtcNow;
        }
        public virtual Guid EventId { get; init; }
        public virtual DateTime CreatedOn { get; init; }
    }
}
```
### Define a root entity with Domain event collection. Business entity will inherite from this root
```
    public abstract class RootEntity
    {
        private List<BaseDomainEvent> _events;
        public IReadOnlyList<BaseDomainEvent> Events => _events.AsReadOnly();

        protected RootEntity()
        {
            _events = new List<BaseDomainEvent>();
        }

        protected void AddEvent(BaseDomainEvent @event)
        {
            _events.Add(@event);
        }

        protected void RemoveEvent(BaseDomainEvent @event)
        {
            _events.Remove(@event);
        }

        public void ClearAllEvents()
        {
            _events = new List<BaseDomainEvent>();
        }
    }
```
### Example use: create a OnPayslipAddedDomainEvent for the User entity with Payslip as event property
```
    public class OnPayslipAddedDomainEvent : BaseDomainEvent
    {
        public Payslip Payslip { get; set; }
    }
```
### In one of User entity's method, add the event to User entity's event collection
```
            if (isPaid && Address != null && payslip.TotalSalary > 0)
            {
                var addEvent = new OnPayslipAddedDomainEvent()
                {
                    Payslip = payslip
                };
                AddEvent(addEvent);

            }
```
## Data layer
### Define a DispatchDomainEventsAsync function in a static mediator class under EF
The function loop thru all entities, fires all domain events and then clear them.
```
    static class MediatorExtension
    {
        public static async Task DispatchDomainEventsAsync(this IMediator mediator, EFContext ctx)
        {
            var domainEntities = ctx.ChangeTracker
                .Entries<RootEntity>()
                .Where(x => x.Entity.Events != null && x.Entity.Events.Any());

            var domainEvents = domainEntities
                .SelectMany(x => x.Entity.Events)
                .ToList();

            domainEntities.ToList()
                .ForEach(entity => entity.Entity.ClearAllEvents());

            foreach (var domainEvent in domainEvents)
                await mediator.Publish(domainEvent);
        }
    }
```
### In UnitOfWork, modify the SAVE command.
* the author encourages us to adopt "Eventual Consistency".
```
    public async Task<int> SaveChangesAsync()
    {
        // Dispatch Domain Events collection. 
        await _mediator.DispatchDomainEventsAsync(_dbContext);

        // Commits all entity changes, including domain events
        return await _dbContext.SaveChangesAsync();

        // Or fire domain event after commit with a separate unit of work (Eventual Consistency)
    }
```
## Service Layer
### define a OnPayslipAddedDomainEventHandler that handles the OnPayslipAddedDomainEvent we define in the business layer.
```
namespace Service.DomainEventHandlers
{
    public class OnPayslipAddedDomainEventHandler
        : INotificationHandler<OnPayslipAddedDomainEvent>
    {
        public IUnitOfWork _unitOfWork;
        public OnPayslipAddedDomainEventHandler(IUnitOfWork unitOfWork)
        {
            this._unitOfWork = unitOfWork;
        }
        public async Task Handle(OnPayslipAddedDomainEvent notification, CancellationToken cancellationToken)
        {
...
            var repository = _unitOfWork.UserRepository();
            var user = await repository.GetAsync(_ => _.Id == notification.Payslip.User.Id);
            if (user != null)
            {
                user.SendPayslipLetter(notification.Payslip, letter);
                await repository.UpdateAsync(user);
            }
        }
```
## autofac injection of domain event handler
### register the static mediator class and each domain event handler
```
            // register the static mediator we defined in Data layer
            builder.RegisterAssemblyTypes(typeof(IMediator).Assembly)
                .AsImplementedInterfaces();
            // register each and every event handlers
            builder.RegisterAssemblyTypes(typeof(OnPayslipAddedDomainEventHandler).Assembly)
                .AsClosedTypesOf(typeof(INotificationHandler<>));
            // register Service Factory
            builder.Register<ServiceFactory>(context =>
            {
                var componentContext = context.Resolve<IComponentContext>();
                return t => { object o; return componentContext.TryResolve(t, out o) ? o : null; };
            });
```






