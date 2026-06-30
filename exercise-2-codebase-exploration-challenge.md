# Exercise 2: Codebase Exploration Challenge - Task Manager Codebase
**Student:** Khanyisile  
**Course:** WeThinkCode Generative AI  
**Exercise:** Codebase Exploration Challenge

---

## Part 1: Understanding a Specific Feature (Task Creation & Status Updates)

### Main components involved in task creation:

| Job | File |
|-----|------|
| Receives the command | `cli.py` |
| Does the actual work | `task_manager.py` — `create_task(self, title, description, priority_value, due_date_str, tags)` |
| Defines the blueprint | `models.py` |
| Saves the task | `storage.py` — `save(self)` |

### Execution flow:
```
User types command
       ↓
cli.py receives arguments (title, description, priority, due_date, tags)
       ↓
task_manager.py creates the task — create_task(...)
       ↓
models.py provides the blueprint (Task, TaskPriority, TaskStatus)
       ↓
storage.py saves the task — save(self)
       ↓
Task stored as a JSON file
```

### How data is stored:
Tasks are saved as a JSON file on the computer, containing fields like id, title, description, priority, status, created_at, due_date, and tags.

### Interesting design pattern discovered:
**Separation of concerns** — each file has one specific job (cli.py handles commands, task_manager.py handles logic, models.py defines data structures, storage.py handles persistence).

---

## Part 2: Deepen Understanding Through Guided Questions (Task Prioritization System)

### Key function found:
```python
def update_task_priority(self, task_id, new_priority_value)
```

### Guided Q&A:

| Question | Answer |
|---------|--------|
| How does the program find the task? | It loops through all tasks checking `task_id` until it finds a match |
| What if task_id doesn't exist? | An error is raised (task not found) |
| What values can priority be? | A number — 1=Low, 2=Medium, 3=High, 4=Urgent |
| Where is the change saved permanently? | `storage.py` using the `save(self)` function |

### Initial vs final understanding:
Initially thought updating priority was a simple, direct change. Learned it actually involves searching through the task list, validating the new value, and saving the change to persist it.

### Misconceptions clarified:
Did not initially realize the program needs to search for the task by ID before it can update it.

---

## Part 3: Mapping Data Flow (Marking a Task as Complete)

### Key function found:
```python
def update_task_status(self, task_id, new_status_value)
```

### Data flow diagram:
```
cli.py (user types: python cli.py status 1 done)
   ↓
task_manager.py — update_task_status(self, task_id, new_status_value)
   1. Search for task (loop through tasks by task_id)
   2. Validate status (check against models.py)
   3. Update task object's status field
   4. Update completed_at if status = "done"
   ↓
models.py — validates TaskStatus value
   ↓
storage.py — save(self) writes updated task list to JSON file
```

### State changes that occur:

| Field | Before | After |
|-------|--------|-------|
| `status` | "pending" | "done" |
| `completed_at` | None | Today's date |
| `updated_at` | old date | Today's date |

### Potential points of failure:
- `task_id` not found → error
- Invalid status value → error if not in TaskStatus
- File write failure → if storage.py can't write to disk
- Concurrent updates → risk of data being overwritten if two commands run simultaneously

### How changes are persisted:
The task is updated in memory first, then `task_manager.py` calls `storage.py`'s `save(self)` function, which writes the entire task list to a JSON file, making the changes permanent.

---

## Part 4: Reflection and Presentation

### Expected outcomes review:

| Outcome | Achieved |
|--------|----------|
| Explain how the task manager works at a high level | ✅ Yes |
| Describe the data flow for key features | ✅ Yes |
| Understand how the code organizes and manages state | ✅ Yes |
| Demonstrate effective use of AI prompts | ✅ Yes |
| Identify which prompt strategies work best | ✅ Yes |

### Which prompt strategy worked best:

- **Prompt 1 (Understand a specific feature)** — Best for identifying which files are involved in a feature and getting an overview of the components.
- **Prompt 2 (Guided questions)** — Best for testing and deepening existing knowledge through Q&A rather than just being told the answer.
- **Prompt 3 (Mapping data flow)** — Best for seeing the full end-to-end picture of how data moves through the application, including failure points and persistence.

**Conclusion:** Each prompt strategy serves a different purpose — Prompt 1 for initial orientation, Prompt 2 for active learning/testing understanding, and Prompt 3 for a complete system-level view. Using all three together gives the most thorough understanding of unfamiliar code.

---

*Submitted as part of WeThinkCode Generative AI Course — Exercise: Codebase Exploration Challenge*
