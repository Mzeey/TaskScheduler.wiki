# UserManagementLib
`UserManagementLib` is a library in the `TaskScheduler` solution that provides user management functionality for the Task Scheduler application. This library handles operations related to user authentication, registration, profile management, and account deletion.

## Classes
The `UserManagementLib` library provides the following classes:

### UserService
The UserService class is responsible for managing user-related operations such as creating a new user, authenticating users, updating user profiles, changing passwords, deleting user accounts, and retrieving user information. It communicates with the database through the User Repository to perform these operations.

## Methods
The `UserService` class includes the following methods:

* `CreateUserAsync`: Creates a new user in the system with the provided information (first name, last name, username, password, email, and user role). Returns the created user.
* `UpdateUserAsync`: Updates the profile information of a user with the provided user ID and new information (first name, last name, and email). Returns the updated user.
* `DeleteUserAsync`: Deletes a user account from the system based on the provided user ID. Returns a boolean indicating the success of the operation.
* `GetUserAsync`: Retrieves a user from the system based on the provided user ID. Returns the retrieved user.
* `GetUserByUsernameAsync`: Retrieves a user from the system based on the provided username. Returns the retrieved user.
* `ChangeUserRoleAsync`: Changes the role of a user based on the provided user ID and new user role. Returns the updated user.
* `ChangeUserPassword`: Changes the password of a user based on the provided user ID, old password, and new password. Returns the updated user.
* `GetAllUsersAsync`: Retrieves all users from the system. Returns a collection of users.
* `LoginAsync`: Authenticates a user with the provided username and password. Returns an authentication token.
* `LogoutAsync`: Logs out a user by invalidating the provided authentication token. Returns a boolean indicating the success of the operation.
* `GetLoggedInUserId`: Retrieves the user ID of the currently logged-in user.
## Dependencies
The `UserManagementLib` library depends on the `DbContextLib` and `EntitiesLib` projects in the `TaskScheduler` solution. It utilizes the `TaskSchedulerDbContext` to interact with the database and the User and Role entities from the `EntitiesLib` project.

For more information about the `UserManagementLib` and its usage, refer to the source code and documentation in the `UserManagementLib` Project in the `TaskScheduler` solution.