Next, we will rewrite the `Get()` method created by the template in the `WeatherForecastController` class. This is a simple method that generates 5 `WeatherForecast` objects, randomly choosing the temperature and the summary for each one. Refactoring this to use CQRS and MediatR is straightforward:
* Create a class representing our query "request" object to be sent
* Create a class to handle our request
* Send an instance of our query object to MediatR, and let it handle the rest

Let's see how that looks in detail. First we need to create an object that will represent the message sent from our HTTP framework to our app:
```
    public class WeatherForecastQuery : IRequest<IEnumerable<WeatherForecast>> { }
```
Now we need to implement our handler class! MediatR will initialize this class for us and pass along our message (i.e. `WeatherForecastQuery`) to it's handler method. It will accept the `WeatherForecastQuery` message and return an `IEnumerable<WeatherForecast`.

First thing we will have to do is move the `Summaries` array out of the controller and into our `WeatherForecastQueryHandler` so that the `Handle()` method can access it. Next, copy and paste the following code into the `Handle()` method:
```
    public class WeatherForecastQueryHandler : IRequestHandler<WeatherForecastQuery, IEnumerable<WeatherForecast>>
    {
        private static readonly string[] Summaries = new[]
        {
            "Freezing", "Bracing", "Chilly", "Cool", "Mild", "Warm", "Balmy", "Hot", "Sweltering", "Scorching"
        };
        
        public async Task<IEnumerable<WeatherForecast>> Handle(WeatherForecastQuery request, CancellationToken cancellationToken)
        {
            var rng = new Random();
            return await Task.FromResult(Enumerable.Range(1, 5)
                .Select(index => new WeatherForecast
                {
                    Date = DateTime.Now.AddDays(index),
                    TemperatureC = rng.Next(-20, 55),
                 F   Summary = Summaries[rng.Next(Summaries.Count())]
                }));
        }
    }
```
Notice how most of this code is taken straight from the controller? That's because we are taking the business logic out of the controller and moving it to our app, letting ASP.NET do what it does best which is handling HTTP. It is not necessary here, but our `WeatherForecastQueryHandler` is able to take dependencies (DB context, cache, appsettings, etc) into it's constructor using dependency injection. We will see that come into play on the next page.

The last thing we have to do is rewrite our `WeatherForecastController` to use MediatR. First, we will inject `IMediator` into the constructor, and then call it's `Send()` method and give it a `WeatherForecastQuery` in response to an HTTP request.
```
    [ApiController]
    [Route("[controller]")]
    public class WeatherForecastController : ControllerBase
    {
        private readonly IMediator _mediator;
        public WeatherForecastController(IMediator mediator)
        {
            _mediator = mediator;
        }

        [HttpGet]
        public async Task<IEnumerable<WeatherForecast>> Get()
        {
            return await _mediator.Send(new WeatherForecastQuery());
        }
    }
```

See how nice and small it is? We have successfully taken simple HTTP endpoint and moved it's logic into a Query Handler using MediatR. In [Command](https://github.com/brandon-irl/ASPCore_CQRS/wiki/Command), let's look at how to handle a simple Command in CQRS.