# EntitiesLib
`EntitiesLib` is a library in the TaskScheduler solution that provides the entity classes representing the data structures used in the application. These entities are used for modelling the users and tasks in the Task Scheduler application.

## Classes
The `EntitiesLib` library provides the following classes:

### User
The `User` class represents a user in the Task Scheduler application. It contains properties such as Id, `FirstName`, `LastName`, `Username`, `Password`, `Email`, and `RoleId` to store the user's information.

### TaskItem
The `TaskItem`class represents a task in the Task Scheduler application. It contains properties such as `Id`, `Title`, `Description`, `DueDate`, `Status`, and `UserId` to store the task details.

### AuthenticationToken
The `AuthenticationToken` class represents an authentication token in the Task Scheduler application. It contains properties such as `TokenId`, `UserId`, `Token`, `ExpirationDate`, and `IssuedDate `to store the token information. It also has a User property to establish a relationship with the `User`entity.

### Role
The `Role` class represents a role in the Task Scheduler application. It contains properties such as `Id`and `Title`to store the role information. It also has a Users property to establish a relationship with the `User` entity.


## Usage
The entity classes provided by `EntitiesLib` are used by other components in the TaskScheduler solution, such as the `UserManagementLib `and `TaskSchedulerLib`, to handle the data operations and business logic.

For more information about the entity classes and their properties, refer to the source code and documentation in the `EntitiesLib` project folder in the `TaskScheduler` solution.