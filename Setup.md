1. Create a new web API project: `dotnet new webapi -n MyNewProject`
2. Install the MediatR package via NuGet: `dotnet add package MediatR`
3. Install the MediatR extensions package via NuGet: `dotnet add package MediatR.Extensions.Microsoft.DependencyInjection`
4. Configure MediatR. In `Startup.cs`, add `using MediatR;` to the top of the class and call `services.AddMediatR(typeof(Startup));`
5. In our app, we will be organizing our project by feature, instead of by layer. Create a new folder in the top-level of the project called `Features`
6. Move the `WeatherForecast.cs` file into the `Features` folder
7. In the `Controllers\WeatherForecastController.cs` file, copy the `WeatherForecastController` class (along with it's attributes), and paste it below the `WeatherForecast` class in `Features\WeatherForecast.cs`. While you are at it, copy the `using` statements over as well to resolve any errors.
8. You are now free to delete the `Controllers\WeatherForecastController.cs` file.
9. Run the application using `dotnet run`. If you navigate to https://localhost:5001/WeatherForecast, you should see a JSON object representing weather forecasts returned from your application.

In [Query](https://github.com/brandon-irl/ASPCore_CQRS/wiki/Query), we will refactor our `WeatherForecastController` to use MediatR and separate our logic from our controller.
