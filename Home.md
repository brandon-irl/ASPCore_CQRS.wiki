# Intro

**ASPCore_CQRS** is a simple demonstration of one way to implement the CQRS pattern in ASP.NET core utilizing the mediator approach and the third-
party [MediatR](https://github.com/jbogard/MediatR) library. CQRS stands for Command Query Responsibility Segregation and, in short, is a principle where methods are separated into either **Commands** or **Queries** (rarely both) and each is implemented with differing objects. CQRS itself is relatively simple but is easy to mix up with other things that CQRS enables, such as Event Sourcing or Messaging. CQRS facilitates other patterns and technologies if it fits in well, it is not defined by them.

[MediatR](https://github.com/jbogard/MediatR) is a .NET implementation of the mediator pattern, which is a way to decouple the communication between objects. This is really useful in ASP.NET web API projects because it allows us to separate our framework (HTTP and MVC) from our code. Decoupling in this way allows us to create an application that can be accessed in multiple ways, and ASP is just one of them. We can view this approach as MediatR _mediating_ a discussion between HTTP requests and our application.

Let's start by creating our project.