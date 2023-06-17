# DbContextLib
`DbContextLib` is a library in the TaskScheduler solution that provides the database context for managing the application's interaction with the underlying database. This library handles the data access and manipulation tasks using Entity Framework Core.
## Classes
The `DbContextLib` library provides the following class:

### TaskSchedulerDbContext
The TaskSchedulerDbContext class represents the database context for the Task Scheduler application. It inherits from the DbContext class provided by Entity Framework Core. This class includes properties representing the collections of User and Task entities in the database.

### Properties
* `Users`: Represents the collection of User entities in the database.
* `Tasks`: Represents the collection of Task entities in the database.
* `AuthenticationTokens`: Represents the collection of AuthenticationToken entities in the database.
* `Roles`: Represents the collection of Role entities in the database.\

This library references the EntitiesLib project in the TaskScheduler solution, which contains the entity classes used by the DbContext.

For more information about the TaskSchedulerDbContext and its usage, refer to the source code in the TaskSchedulerDbContext.cs file in the `DbContextLib` project folder