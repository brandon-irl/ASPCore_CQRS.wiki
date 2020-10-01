A command is request to change the state of our domain. We are going to add a new action to our controller that allows the user to add a new possible Summary to weather forecasts. To facilitate that, we will create new command objects to represent our action message and handler. Then we will send a request to MediatR to handle the action separately.

Let's create a command message object to allow for that. The object will be called `WeatherForecastAddSummary` and will have a `Summary` property to contain the new summary string.
```
    public class WeatherForecastAddSummary : IRequest
    {
        public string Summary { get; set; }
    }
```
Next, we can create our handler, named `WeatherForecastAddSummaryHandler`:
```
    public class WeatherForecastAddSummaryHandler : AsyncRequestHandler<WeatherForecastAddSummary>
    {
        protected override Task Handle(WeatherForecastAddSummary request, CancellationToken cancellationToken)
        {
            // Add summary to summaries here... But, how?
        }
    }
```
MediatR will send our `WeatherForecastAddSummary` to an instance of `WeatherForecastAddSummaryHandler` for us, all we need to do is handle the message. But, how do we do that? Remember, we are trying to add a new summary to our list of possible summaries, but that data currently belongs to a completely separate handler (`WeatherForecastQueryHandler`). How are we supposed to access it?
## Service
The answer is to create a new object whose job it is to properly handle that data. It will provide methods to access and mutate that data to other classes, but control of the data will solely be it's responsibility. It will provide that data as a service to other objects that request access to it. For this reason, we will call this object `WeatherForecastService`. Let's implement this service and take a look at what it does:
```
    public class WeatherForecastService
    {
        private List<string> Summaries = new List<string> { "Freezing", "Bracing", "Chilly", "Cool", "Mild", "Warm", "Balmy", "Hot", "Sweltering", "Scorching" };

        public IList<string> GetSummaries() => Summaries;

        public void AddSummary(string summaryName)
        {
            if(!Summaries.Contains(summaryName))
                Summaries.Add(summaryName);
        }
    }
```
First, you'll notice that we moved `Summaries` out of `WeatherForecastQueryHandler` and into our service. We have also changed it to a `List<string>`. This is so that we can add new summaries to it. `WeatherForecastService` has two methods, `GetSummaries()` and `AddSummary()`. The first, simply returns a reference to our `Summaries` list and the second takes a new `summaryName`, checks to see if it's already in the list, and adds it if it isn't. Notice that `Summaries` is private, the only way to access it is through the methods provided by the service. This is so that the data that belongs to the service is mutated in predictable ways, and only exposes that which it needs to expose through it's methods. Our handlers will all need access to the same instance of the `WeatherForecastService` so that they share the same data. To do that, we will confiugre ASP.NET Core to provide it as a singleton through dependency injection. In `Startup.cs`, we add this line to the `ConfigureServices` method: `services.AddSingleton(typeof(Features.WeatherForecast.WeatherForecastService));`. Next, in our handlers, we take in the service as a dependency in the constructor.
First in `WeatherForecastQueryHandler`:
```
    public class WeatherForecastQueryHandler : IRequestHandler<WeatherForecastQuery, IEnumerable<WeatherForecast>>
    {
        private readonly WeatherForecastService _service;

        public WeatherForecastQueryHandler(WeatherForecastService service)
        {
            _service = service;
        }

        public async Task<IEnumerable<WeatherForecast>> Handle(WeatherForecastQuery request, CancellationToken cancellationToken)
        {
            var rng = new Random();
            var summaries = _service.GetSummaries();
            return await Task.FromResult(Enumerable.Range(1, 5)
                .Select(index => new WeatherForecast
                {
                    Date = DateTime.Now.AddDays(index),
                    TemperatureC = rng.Next(-20, 55),
                    Summary = summaries[rng.Next(summaries.Count())]
                }));
        }
    }
```
And last in `WeatherForecastAddSummaryHandler`:
```
    public class WeatherForecastAddSummaryHandler : AsyncRequestHandler<WeatherForecastAddSummary>
    {
        private readonly WeatherForecastService _service;

        public WeatherForecastAddSummaryHandler(WeatherForecastService service)
        {
            _service = service;
        }
        protected override Task Handle(WeatherForecastAddSummary request, CancellationToken cancellationToken)
        {
            // Do whatever validation you need here
            _service.AddSummary(request.Summary);
            return Task.CompletedTask;
        }
    }
```
We also went ahead and called the `AddSummary()` method on our service from our handle method to fully implement it!

The last thing we have to do is wire it up from the controller
## Controller
We will add a new endpoint to the controller, that takes in a new summary to add to the list through it's query string. Then we will create our `WeatherForecastAddSummary` object with it, and send it through MediatR which will then invoke our handler.
```
        [HttpPost]
        public async Task<IActionResult> Post(string newSummary)
        {
            await _mediator.Send(new WeatherForecastAddSummary { Summary = newSummary });
            return NoContent();
        }
```

And there we have it! A very simple command endpoint that decouples our HTTP logic from our business logic using a mediator. On the [last page](https://github.com/brandon-irl/ASPCore_CQRS/wiki/Pipeline), we will create a Pipeline in which multiple handlers can respond to (and mutate) a request in turn.