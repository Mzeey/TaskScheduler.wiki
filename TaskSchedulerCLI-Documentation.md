# TaskSchedulerCLI
`TaskSchedulerCLI` is a command-line interface (CLI) application in the TaskScheduler solution that allows users to interact with the Task Scheduler application through the command line. It provides a menu-based interface for performing various actions such as creating tasks, editing tasks, deleting tasks, viewing task details, managing user profiles, and more.

## Classes
The TaskSchedulerCLI includes the following classes:

### TaskSchedulerApp
The TaskSchedulerApp class is the entry point of the CLI application. It handles the overall execution flow, including the login process and main menu navigation.

### UserApp
The `UserApp` class handles user-related actions such as creating an account, logging in, editing user profile, changing password, deleting the account, viewing profile details, and logging out.

### TaskApp
The `TaskApp` class handles task-related actions such as creating a task, editing task details, deleting a task, viewing task details, and viewing user-specific tasks.

### MenuHandler
The `MenuHandler` class provides methods for displaying the login menu and the main menu options.

## Usage
To use the `TaskSchedulerCLI`, run the application from the command line or an integrated development environment (IDE) console. The CLI will prompt you with options and instructions to perform various actions within the Task Scheduler application.

## Dependencies
The `TaskSchedulerCLI` depends on the `UserManagementLib` and `TaskSchedulerLib` projects in the `TaskScheduler` solution. It utilizes the `IUserService` and `ITaskService` interfaces from the `UserManagementLib` and `TaskSchedulerLib` libraries to interact with user and task data.

For more information about the `TaskSchedulerCLI` and its usage, refer to the source code in the TaskSchedulerCLI Project in the `TaskScheduler` solution.