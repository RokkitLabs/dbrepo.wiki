# Getting Started

To get started you will need to add the package through [NuGet](https://www.nuget.org/), and add it to either your project you wish to use it in, or your entire solution.

To use this you must have Entity Framework Core set up already, in these examples we will assume EF has already been setup by yourself, for more information on how to set up EF Core head to the [Microsoft Docs](https://docs.microsoft.com/en-us/ef/core/get-started/overview/first-app?tabs=netcore-cli)

## Basic Usage

In the library we use things called DbRepos, to get a DbRepo for a class, e.g. User, you will use the extension method for DbContext `GetRepo<>()`
below we show how to do this.
```cs
using DbRepo;
...
//Create a new context
MyDbContext context = new MyDbContext();
//Get repo from context
DbRepo<User> userRepo = context.GetRepo<User>();
```
In this example we show the instantiation of your EF database context, and how to get a repo for a class of `User`

## Inserting an entry

Following on from the example above, we will be inserting a user into our database using our newly created DbRepo
```cs
using DbRepo;
...
DbRepo<User> userRepo = context.GetRepo<User>();

//Create a new user
User newUser = new User {
    Id = 123,
    Username = "Test User"
};
//Await the insertion of the newUser
await userRepo.InsertOneAsync(newUser).ConfigureAwait(false);
```

## Getting an entry
In this example we will show you how to use our method of getting entries using a DbRepo

```cs
using DbRepo
...
DbRepo<User> userRepo = context.GetRepo<User>();
//Get the user
User firstDbRepoUser = await UserRepo.FindOneAsync(new { Id = 123 }).ConfigureAwait(false);
//Should be the User we inserted above.
```
Instead of a typical Linq query we use an object to search for entries within the database, so in this example you create a new object with a property of Id set to the Id that you wish to look for in the database, you can do this with any parameter that is in the class.
