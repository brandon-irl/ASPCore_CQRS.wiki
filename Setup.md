**ASPCore_CQRS** is a simple demonstration of one way to implement the CQRS pattern in ASP.NET core utilizing the mediator approach and the third-
party [MediatR](https://github.com/jbogard/MediatR) library. CQRS stands for Command Query Responsibility Segregation and, in short, is a principle where methods are separated into either **Commands** or **Queries** (rarely both) and each is implemented with differing objects. CQRS itself is relatively simple but is easy to mix up with other things that CQRS enables, such as Event Sourcing or Messaging. CQRS facilitates other patterns and technologies if it fits in well, it is not defined by them.

[MediatR](https://github.com/jbogard/MediatR) is a .NET implementation of the mediator pattern, which is a way to decouple the communication between objects. This is really useful in ASP.NET web API projects because it allows us to separate our framework (HTTP and MVC) from our code. Decoupling in this way allows us to create an application that can be accessed in multiple ways, and ASP is just one of them. We can view this approach as MediatR _mediating_ a discussion between HTTP requests and our application.

Let's start by creating our project.

## Setup
1. Create a new web API project: `dotnet new webapi -n MyNewProject`
2. Install the MediatR package via NuGet: `dotnet add package MediatR`
3. Install the MediatR extensions package via NuGet: `dotnet add package MediatR.Extensions.Microsoft.DependencyInjection`
4. Configure MediatR. In `Startup.cs`, add `using MediatR;` to the top of the class and call `services.AddMediatR(typeof(Startup));`
5. In our app, we will be organizing our project by feature, instead of by layer. Create a new folder in the top-level of the project called `Features`
6. Move the `WeatherForecast.cs` file into the `Features` folder
7. In the `Controllers\WeatherForecastController.cs` file, copy the `WeatherForecastController` class (along with it's attributes), and paste it below the `WeatherForecast` class in `Features\WeatherForecast.cs`. While you are at it, copy the `using` statements over as well to resolve any errors.
8. You are now free to delete the `Controllers\WeatherForecastController.cs` file.
9. Run the application using `dotnet run`. If you navigate to https://localhost:5001/WeatherForecast, you should see a JSON object representing weather forecasts returned from your application.

On the next page, we will refactor our `WeatherForecastController` to use MediatR and separate our logic from our controller.
