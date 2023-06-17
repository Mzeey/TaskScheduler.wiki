# TaskSchedulerLib
`TaskSchedulerLib` is a library in the `TaskScheduler` solution that provides task management functionality for the Task Scheduler application. This library handles operations related to creating tasks, editing tasks, deleting tasks, changing task status, and retrieving task information.

## Classes
The `TaskSchedulerLib` library provides the following classes:

### TaskService
The `TaskService` class is responsible for managing task-related operations such as creating a new task, editing task details, deleting tasks, changing task status, and retrieving task information. It communicates with the database through the Task Repository to perform these operations.

## Methods
The `TaskService` class includes the following methods:

* `CreateTaskAsync`: Creates a new task in the system with the provided information (title, description, user ID, and due date). Returns the created task.
* `EditTaskAsync`: Edits the details of a task with the provided task ID and new information (title, description, and due date). Returns the updated task.
* `DeleteTaskAsync`: Deletes a task from the system based on the provided task ID. Returns a boolean indicating the success of the operation.
* `ChangeTaskStatusAsync`: Changes the status of a task based on the provided task ID and new task status. Returns a boolean indicating the success of the operation.
* `GetTasksAsync`: Retrieves all tasks from the system. Returns a collection of tasks.
* `GetTasksByUserId`: Retrieves tasks associated with a specific user based on the provided user ID. Returns a collection of tasks.
* `GetTaskById`: Retrieves a task from the system based on the provided task ID. Returns the retrieved task.
## Dependencies
The `TaskSchedulerLib` library depends on the `DbContextLib` and `EntitiesLib` projects in the TaskScheduler solution. It utilizes the `TaskSchedulerDbContext` to interact with the database and the `TaskItem` entity from the `EntitiesLib` project.

For more information about `TaskSchedulerLib` and its usage, refer to the source code and documentation in the `TaskSchedulerLib` Project in the `TaskScheduler` solution.