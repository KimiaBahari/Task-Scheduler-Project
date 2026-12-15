# Task Scheduler 🗓️

A simple Python-based task scheduler that allows users to create, manage, and receive desktop notification reminders for scheduled tasks.

## Features

- **Add Tasks:** Create tasks with a name and a scheduled time.
- **Remove Tasks:** Delete tasks by name.
- **List Tasks:** Display all currently scheduled tasks.
- **Task Reminders:** Receive desktop notifications when scheduled tasks are due.
- **Simple Menu:** Manage tasks through an interactive command-line interface.

## Requirements

- Python 3.8 or later
- pip

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/KimiaBahari/Task-Scheduler-Project.git
cd Task-Scheduler-Project
```

### 2. Install Dependencies

```bash
pip install -r Requirements.txt
```

If you prefer, you can install the dependencies directly:

```bash
pip install schedule plyer
```

## Usage

Run the application:

```bash
python project.py
```

The application displays the following menu:

```text
Task Scheduler App

Menu:
1. Add Task
2. Remove Task
3. List Tasks
4. Start Scheduler
5. Quit
```

### Available Operations

| Option | Description |
|---|---|
| 1 | Add a new task |
| 2 | Remove an existing task |
| 3 | Display all scheduled tasks |
| 4 | Start the scheduler |
| 5 | Exit the application |

### Adding a Task

Enter a task name and its scheduled time in `HH:MM` format.

Example:

```text
Enter task name: Study Python
Enter task time: 18:30
```

### Starting the Scheduler

Choose option `4` to start checking scheduled tasks.

The application checks the current time every minute. When a task is due, it sends a desktop notification and removes that task from the active task list.

**Note:** Tasks are stored in memory only. They are not saved when the application exits. Starting the scheduler also blocks the menu until the scheduler is interrupted.

## Running Tests

The project includes unit tests written with Python's built-in `unittest` framework.

Run the tests using:

```bash
python Test.txt
```

## Project Structure

```text
Task-Scheduler-Project/
│
├── project.py
├── Test.txt
├── Requirements.txt
└── README.md
```

## Future Improvements

Possible future enhancements include:

- Persistent task storage.
- Recurring tasks.
- Task priorities and categories.
- Improved time input validation.
- More flexible notification options.
- A graphical user interface.

## Technologies Used

- Python
- Plyer
- Schedule
- Unittest

---

*Built with Python 🐍*
