# Exercise 6: README and User Guide Documentation - TaskManager Project
**Student:** Khanyisile  
**Course:** WeThinkCode Generative AI  
**Exercise:** README and User Guide Documentation

---

## Option Chosen
**Option 3: Document the Task Manager project** (from the Code Comprehension exercise)

---

## 1. Project Information Used

| Field | Value |
|-------|-------|
| Project name | TaskManager |
| Description | A Python CLI application for managing tasks |
| Key features | Create, list, update status/priority, tag, delete tasks |
| Technologies | Python 3.11+, standard library only (json, argparse, datetime) |
| Installation requirements | Python 3.11+, Git |

---

## 2. README Generated Using Prompt 1 (Project README Generation)

```markdown
# TaskManager

A simple, lightweight command-line task management application built in Python.
TaskManager helps you create, organize, and track tasks directly from your
terminal — no external dependencies required.

## Features

- Create tasks with title, description, priority, due date, and tags
- List all tasks with their current status
- Update task status (pending, in_progress, done, cancelled)
- Update task priority (Low, Medium, High, Urgent)
- Add or remove tags from tasks
- View detailed information for a specific task
- Delete tasks
- View task statistics

## Technologies Used

- Language: Python 3.11+
- Architecture: Command Line Interface (CLI)
- Storage: JSON file (local persistence)
- Dependencies: Python standard library only (datetime, json, argparse)

## Installation

### Prerequisites
- Python 3.11 or higher
- Git

### Steps

1. Clone the repository:
git clone https://github.com/wethinkcode/ai-code-exercises

2. Navigate to the TaskManager folder:
cd ai-code-exercises/use-cases/code-algorithms/python/TaskManager

3. No additional installation needed — TaskManager uses only Python's standard library.

## Usage

### Create a task
python cli.py create "Finish report" --description "Quarterly report for management" --priority 2 --due "2026-07-15" --tags "work,urgent"

### List all tasks
python cli.py list

### View a specific task
python cli.py show 1

### Update task status
python cli.py status 1 done

### Update task priority
python cli.py priority 1 3

### Delete a task
python cli.py delete 1

### View statistics
python cli.py stats

## Project Structure

TaskManager/
├── cli.py               # Entry point — handles all user commands
├── models.py             # Defines Task, TaskStatus, TaskPriority
├── storage.py             # Saves/loads tasks as JSON
├── task_manager.py         # Business logic — creates, updates, manages tasks
├── task_list_merge.py       # Merges task lists from multiple sources
├── task_parser.py           # Parses raw data into Task objects
├── tests/                    # Test suite
└── README.md

## Configuration

TaskManager stores tasks locally in a JSON file. No additional configuration
is required for basic usage. Priority levels are defined as:

| Value | Priority |
|-------|----------|
| 1 | Low |
| 2 | Medium |
| 3 | High |
| 4 | Urgent |

## Troubleshooting

**"Command not found" error**
Make sure you're running commands from inside the TaskManager directory, and
that Python is added to your system PATH.

**"Unrecognized arguments" error**
Check for missing spaces between command-line flags.

**Tasks not saving**
Ensure the application has write permissions in its working directory.

## Contributing

Contributions are welcome! Please open an issue to discuss proposed changes
before submitting a pull request. Make sure to add tests for any new
functionality in the tests/ directory.

## License

This project is provided as part of the WeThinkCode AI Code Exercises
repository for educational purposes.
```

---

## 3. Step-by-Step Guide Created Using Prompt 2 ("How to Create and Track a Task")

**User experience level:** Beginner

### Prerequisites
- Python 3.11 or higher installed
- TaskManager repository cloned to your computer
- Terminal/Command Prompt access
- Inside the TaskManager project folder

### Steps

**Step 1: Open Your Terminal**
```bash
cd ai-code-exercises/use-cases/code-algorithms/python/TaskManager
```

**Step 2: Create a New Task**
```bash
python cli.py create "Submit assignment" --description "Finish and submit AI course exercise" --priority 1 --due "2026-07-05" --tags "school,urgent"
```

**Step 3: View Your Task List**
```bash
python cli.py list
```

**Step 4: View Task Details**
```bash
python cli.py show 1
```

**Step 5: Update the Task's Status**
```bash
python cli.py status 1 in_progress
python cli.py status 1 done
```

**Step 6: Confirm the Update**
```bash
python cli.py list
```

### Common Mistakes to Watch For
- Missing spaces between command-line options
- Wrong date format (must be YYYY-MM-DD)
- Using an invalid priority number (must be 1–4)
- Forgetting quotation marks around titles/descriptions with spaces

### Troubleshooting

| Problem | Solution |
|---------|----------|
| "Unrecognized arguments" error | Check spacing between flags and values |
| Task not appearing in list | Make sure you're in the same folder where the task was created |
| "Task not found" when updating status | Confirm the task ID using `python cli.py list` |
| Command not running at all | Confirm correct folder and Python command (python/python3) |

---

## 4. FAQ Document Created Using Prompt 3

### Getting Started
**Q: What do I need installed to use TaskManager?**
A: Just Python 3.11 or higher — no external packages required.

**Q: How do I start using TaskManager after cloning the repository?**
A: Navigate into the TaskManager folder, then run commands starting with `python cli.py`.

**Q: Do I need to set up a database?**
A: No — tasks are stored locally in a JSON file.

### Common Features and Functionality
**Q: How do I create a new task?**
A: Use the `create` command with title, description, priority, due date, and tags.

**Q: How do I see all my tasks?**
A: Run `python cli.py list`.

**Q: What do the priority numbers mean?**
A: 1 = Low, 2 = Medium, 3 = High, 4 = Urgent.

**Q: How do I mark a task as complete?**
A: `python cli.py status <task_id> done`

**Q: Can I add tags to organize my tasks?**
A: Yes, using the `--tags` flag with comma-separated values.

**Q: How do I delete a task?**
A: `python cli.py delete <task_id>`

### Troubleshooting Common Issues
**Q: I get an "unrecognized arguments" error — what's wrong?**
A: Usually a missing space between command flags.

**Q: My task disappeared after closing the terminal — why?**
A: Make sure you're running commands from the same project folder each time.

**Q: I tried updating a task and got "Task not found" — what happened?**
A: The task ID doesn't exist — confirm it first with `list`.

**Q: Why isn't my due date being accepted?**
A: Dates must be in YYYY-MM-DD format.

### Project Structure and Development
**Q: Which file should I look at if I want to add a new feature?**
A: Depends on the feature — cli.py for commands, task_manager.py for logic, models.py for data fields, storage.py for persistence changes.

**Q: Is TaskManager connected to the internet or any external service?**
A: No — it's fully offline and local.

**Q: Can TaskManager sync between two devices?**
A: There's a task_list_merge.py file that handles merging two task lists with conflict resolution, though it would need an actual remote sync service to work across devices in practice.

---

## Reflection

### Which aspects of the project were most challenging to document?
README creation was the most challenging part, since it needed to cover many different sections at once — installation, usage, configuration, troubleshooting, contributing — and each one needed to accurately reflect how the actual project worked, not just generic boilerplate.

### How did you adjust your prompts to get better results?
I used AI to help generate the documentation, but made sure to give it specific details first — the actual project structure, file names, feature list, and technologies used — rather than letting it guess. This made the README, guide, and FAQ much more accurate to the real TaskManager project instead of a generic CLI tool.

### What did you learn about document structure and organization?
Good document structure means airtight organization — clear headings for each section, numbered steps for processes, and tables for things like configuration options or priority levels. This makes it easy for someone to scan the document and find exactly what they need without reading everything.

### How would you incorporate this approach into your development workflow?
I would write documentation right after building a feature, while the details are still fresh, rather than leaving it until the end of a project. Using Prompt 1 for the overall README, Prompt 2 for guiding new users through specific features, and Prompt 3 for anticipating common questions before users even ask them.

---

*Submitted as part of WeThinkCode Generative AI Course — Exercise: README and User Guide Documentation*
