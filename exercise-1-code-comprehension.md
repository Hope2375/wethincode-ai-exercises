# Exercise 1: Code Comprehension - Task Manager Codebase
**Student:** Khanyisile  
**Course:** WeThinkCode Generative AI  
**Exercise:** Knowing Where to Start

---

## 1. Initial vs Final Understanding

### Initial Understanding
Before doing this exercise, I thought the TaskManager project was simply a project where we would manage tasks. I did not know how the files were connected or how the project was structured internally.

### Final Understanding
After completing the exercise I now understand that the TaskManager is a Python CLI application made up of multiple files, each with a specific responsibility:

| File | Responsibility |
|------|---------------|
| `cli.py` | Entry point — handles all user commands |
| `models.py` | Defines core entities: Task, TaskStatus, TaskPriority |
| `storage.py` | Saves and loads task data as JSON |
| `task_manager.py` | Business logic — the brain of the application |
| `task_list_merge.py` | Merges multiple task lists |
| `task_parser.py` | Converts raw data into Task objects |

---

## 2. Most Valuable Insights from Each Prompt

### Part 1: Understanding Project Structure
- The project uses a **Layered Architecture** where each file has one specific job
- The technology stack is Python 3.11+ with only standard libraries (datetime, json, argparse)
- `cli.py` is the entry point where all commands are received

### Part 2: Finding Feature Implementation
- To add a **CSV Export** feature, two files would need to be modified:
  - `storage.py` — to add the actual export function
  - `cli.py` — to add the export command
- Features need both a **logic layer** and a **command layer**

### Part 3: Understanding Domain Model
- A Task cannot exist meaningfully without a **priority** and a **status**
- `TaskPriority` defines urgency levels (1=Low, 2=Medium, 3=High, 4=Urgent)
- `TaskStatus` tracks progress (pending, in_progress, done, cancelled)
- When a task is completed, `completed_at` is updated and `status` becomes done
- The most valuable insight was that **providing all project information to AI gives more accurate answers**

---

## 3. Approach to Implementing the New Business Rule

**Business Rule:** *"Tasks that are overdue for more than 7 days should be automatically marked as abandoned unless they are marked as high priority."*

### Files to modify:

| File | Change Required |
|------|----------------|
| `models.py` | Add `ABANDONED = "abandoned"` to TaskStatus |
| `task_manager.py` | Add business logic to check overdue tasks and mark them abandoned |
| `cli.py` | Add a new command to trigger the abandoned task rule |

### Logic outline:
1. Check each task's `due_date` against today's date
2. If overdue by more than 7 days AND priority is **not High (3)** or Urgent (4)
3. Update task `status` to `ABANDONED`
4. Update `updated_at` to today's date

### Questions to ask the team before implementing:
- Should tasks that are already `done` or `cancelled` be checked?
- Should the rule run automatically or manually via a command?
- Should users be notified when a task is marked abandoned?

---

## 4. Strategies for Approaching Unfamiliar Code in Future

Through this exercise I developed a clear strategy for reading unfamiliar codebases:

1. **Look at file names first** — file names give clues about what each file does before even opening them
2. **Read the README** — it contains installation instructions and usage guidance
3. **Skim the main files** — get a sense of how the project is organized
4. **Ask AI with full context** — provide all file names and your initial understanding to get accurate answers
5. **Compare AI answers with your own observations** — this deepens understanding and corrects misconceptions

The most important lesson learned was that **taking time to go through each file carefully** before asking AI leads to better questions and deeper understanding.

---

*Submitted as part of WeThinkCode Generative AI Course — Exercise: Knowing Where to Start*
