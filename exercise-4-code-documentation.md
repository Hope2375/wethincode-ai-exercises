# Exercise 4: Code Documentation - Task List Merging
**Student:** Khanyisile  
**Course:** WeThinkCode Generative AI  
**Exercise:** Code Documentation

---

## 1. Original Code

The code documented is `task_list_merge.py`, specifically the `merge_task_lists` and `resolve_task_conflict` functions, previously explored in the Algorithm Deconstruction Challenge.

```python
import copy

from models import TaskStatus, TaskPriority

def merge_task_lists(local_tasks, remote_tasks):
    """
    Merge two task lists with conflict resolution.

    Args:
        local_tasks: Dictionary of tasks from local source {task_id: task}
        remote_tasks: Dictionary of tasks from remote source {task_id: task}

    Returns:
        tuple: (
            merged tasks dictionary,
            tasks to be created in remote,
            tasks to be updated in remote,
            tasks to be created in local,
            tasks to be updated in local
        )
    """
    merged_tasks = {}
    to_create_remote = {}
    to_update_remote = {}
    to_create_local = {}
    to_update_local = {}

    all_task_ids = set(local_tasks.keys()) | set(remote_tasks.keys())

    for task_id in all_task_ids:
        local_task = local_tasks.get(task_id)
        remote_task = remote_tasks.get(task_id)

        if local_task and not remote_task:
            merged_tasks[task_id] = local_task
            to_create_remote[task_id] = local_task

        elif not local_task and remote_task:
            merged_tasks[task_id] = remote_task
            to_create_local[task_id] = remote_task

        else:
            merged_task, should_update_local, should_update_remote = resolve_task_conflict(
                local_task, remote_task
            )

            merged_tasks[task_id] = merged_task

            if should_update_local:
                to_update_local[task_id] = merged_task

            if should_update_remote:
                to_update_remote[task_id] = merged_task

    return (
        merged_tasks,
        to_create_remote,
        to_update_remote,
        to_create_local,
        to_update_local
    )

def resolve_task_conflict(local_task, remote_task):
    """
    Resolve conflicts between two versions of the same task.

    Returns:
        tuple: (
            merged task,
            should_update_local (bool),
            should_update_remote (bool)
        )
    """
    merged_task = copy.deepcopy(local_task)

    should_update_local = False
    should_update_remote = False

    if remote_task.updated_at > local_task.updated_at:
        merged_task.title = remote_task.title
        merged_task.description = remote_task.description
        merged_task.priority = remote_task.priority
        merged_task.due_date = remote_task.due_date
        should_update_local = True
    else:
        should_update_remote = True

    if remote_task.status == TaskStatus.DONE and local_task.status != TaskStatus.DONE:
        merged_task.status = TaskStatus.DONE
        merged_task.completed_at = remote_task.completed_at
        should_update_local = True
    elif local_task.status == TaskStatus.DONE and remote_task.status != TaskStatus.DONE:
        should_update_remote = True
    elif remote_task.status != local_task.status:
        if remote_task.updated_at > local_task.updated_at:
            merged_task.status = remote_task.status
            should_update_local = True
        else:
            should_update_remote = True

    all_tags = set(local_task.tags) | set(remote_task.tags)
    merged_task.tags = list(all_tags)

    if set(merged_task.tags) != set(local_task.tags):
        should_update_local = True
    if set(merged_task.tags) != set(remote_task.tags):
        should_update_remote = True

    merged_task.updated_at = max(local_task.updated_at, remote_task.updated_at)

    return merged_task, should_update_local, should_update_remote
```

---

## 2. Documentation Generated Using Prompt 1 (Comprehensive Function Documentation)

```python
def merge_task_lists(local_tasks, remote_tasks):
    """
    Merge two task lists from different sources with automatic conflict resolution.

    Compares tasks from a local source and a remote source, identifying which
    tasks are new, which need updating, and resolving conflicts when the same
    task exists in both sources with different data. Uses a "last write wins"
    strategy for most fields, with special handling for completed status and tags.

    Args:
        local_tasks (dict[int, Task]): Dictionary of tasks from the local
            source, keyed by task_id.
        remote_tasks (dict[int, Task]): Dictionary of tasks from the remote
            source, keyed by task_id.

    Returns:
        tuple[dict, dict, dict, dict, dict]: A 5-tuple containing:
            - merged_tasks (dict[int, Task]): The fully merged task dictionary.
            - to_create_remote (dict[int, Task]): Tasks that exist only
              locally and need to be created on the remote source.
            - to_update_remote (dict[int, Task]): Tasks that need their
              remote version updated to match the merge result.
            - to_create_local (dict[int, Task]): Tasks that exist only
              remotely and need to be created on the local source.
            - to_update_local (dict[int, Task]): Tasks that need their
              local version updated to match the merge result.

    Raises:
        AttributeError: If task objects passed in are missing expected
            attributes (e.g. updated_at, status, tags).

    Example:
        >>> local = {1: Task(id=1, title="Buy milk", updated_at=t1)}
        >>> remote = {1: Task(id=1, title="Buy milk (urgent)", updated_at=t2)}
        >>> merged, create_r, update_r, create_l, update_l = merge_task_lists(local, remote)

    Notes:
        - Task IDs are combined using a set union, so duplicates across
          sources are automatically handled.
        - This function does not perform the actual sync (API calls / writes)
          — it only determines what changes are needed on each side.
        - Conflict resolution logic is delegated to resolve_task_conflict.
    """


def resolve_task_conflict(local_task, remote_task):
    """
    Resolve conflicting data between two versions of the same task.

    Determines the correct merged value for each field on a task that exists
    in both the local and remote sources but with differing data. Uses
    timestamp-based "last write wins" for most fields, but applies special
    rules for status (completed always wins) and tags (combined as a union).

    Args:
        local_task (Task): The version of the task from the local source.
        remote_task (Task): The version of the task from the remote source.

    Returns:
        tuple[Task, bool, bool]: A 3-tuple containing:
            - merged_task (Task): The resolved task with merged field values.
            - should_update_local (bool): Whether the local source needs
              to be updated with the merged result.
            - should_update_remote (bool): Whether the remote source needs
              to be updated with the merged result.

    Raises:
        AttributeError: If local_task or remote_task is missing required
            attributes (updated_at, status, tags, etc.).

    Example:
        >>> merged, update_local, update_remote = resolve_task_conflict(local_task, remote_task)
        >>> if update_remote:
        ...     push_to_remote(merged)

    Notes:
        - If remote_task.updated_at == local_task.updated_at exactly,
          the local version wins by default (the comparison uses >,
          not >=).
        - Status follows a special rule: if either task is marked DONE,
          the merged task is marked DONE, regardless of which has the
          newer timestamp.
        - Tags are merged as a union of both sources' tags — no tag is
          ever lost, even if one source is "older."
        - Uses copy.deepcopy on local_task to avoid mutating the
          original task object passed in by the caller.
    """
```

---

## 3. Insights and Improvements Identified Using Prompt 2 (Intent and Logic Explanation)

### High-level intent
This code solves the problem of two-way data synchronization — keeping a local copy of tasks and a remote copy consistent with each other, even when both sides have been edited independently. It functions as a conflict-resolution engine for offline-first or multi-device task management.

### Assumptions and edge cases identified

| Assumption / Edge Case | Detail |
|------------------------|--------|
| Timestamps are reliable | Assumes synchronized/accurate clocks on both sources |
| Ties favor local | Equal `updated_at` values default to local winning |
| "Done" is sticky | Once a task is done on either side, it can't be un-completed by the merge |
| Tags never shrink | Removing a tag on one side won't remove it from merged result unless removed on both sides |
| No deletion handling | A task deleted on one side looks "missing" and would simply get recreated |

### Suggested improvements (without changing functionality)
- Handle deletions explicitly using a `deleted` flag or tombstone record
- Surface true ties (equal timestamps) for visibility instead of silently picking local
- Support tag removal, since the current union strategy always restores tags from the other source
- Add type hints to function signatures for self-documentation

---

## 4. Final Combined Documentation Version

```python
def merge_task_lists(local_tasks, remote_tasks):
    """
    Merge two task lists from different sources with automatic conflict resolution.

    Solves two-way synchronization between a local and a remote task store,
    keeping both consistent even when edited independently. Tasks unique to
    one side are scheduled for creation on the other; tasks present on both
    sides are resolved field-by-field via resolve_task_conflict using a
    "last write wins" strategy, with completed status always taking priority
    and tags always being combined rather than overwritten.

    Args:
        local_tasks (dict[int, Task]): Tasks from the local source, keyed
            by task_id.
        remote_tasks (dict[int, Task]): Tasks from the remote source, keyed
            by task_id.

    Returns:
        tuple[dict, dict, dict, dict, dict]:
            merged_tasks, to_create_remote, to_update_remote,
            to_create_local, to_update_local — the merged result plus
            sync instructions for each source.

    Raises:
        AttributeError: If task objects are missing expected attributes
            (updated_at, status, tags).

    Notes:
        - Does not perform the actual sync (API calls / writes) — only
          determines what needs to change on each side.
        - Assumes reliable, synchronized timestamps between sources;
          clock drift could cause incorrect merge outcomes.
        - Does not currently handle task deletions — a task removed on
          one side will simply be recreated, since it appears "missing."
    """


def resolve_task_conflict(local_task, remote_task):
    """
    Resolve conflicting data between two versions of the same task.

    Uses timestamp-based "last write wins" for most fields (title,
    description, priority, due_date), with two deliberate exceptions:
    completed status always wins regardless of timestamp, and tags are
    always merged as a union so no tag is ever lost.

    Args:
        local_task (Task): Local version of the task.
        remote_task (Task): Remote version of the task.

    Returns:
        tuple[Task, bool, bool]: merged_task, should_update_local,
            should_update_remote.

    Notes:
        - Equal updated_at timestamps default to local winning (uses >,
          not >=) — true ties are not flagged for review.
        - Uses copy.deepcopy(local_task) to avoid mutating the caller's
          original object.
        - Tag removal is not supported: removing a tag on one side will
          not remove it from the merged result unless also removed on
          the other side.
    """
```

---

## Reflection

### Which parts of the documentation were most challenging for the AI?
There were no particularly difficult parts for the AI, because the prompts and code shared were clear and specific.

### What additional information did you need to provide in your prompts?
I had to explain the meaning of the "local" and "remote" cases (i.e. what each represented in the context of syncing) so the documentation correctly reflected the intent of the code, not just its mechanics.

### How would you use this approach in your own projects?
I would use Prompt 1 to generate formal documentation for functions in my Flutter notes app, especially more complex ones like search/filter logic. I'd use Prompt 2 first though, to make sure I actually understand the intent and edge cases of my own code before documenting it — this would help me catch bugs or missing logic early, not just describe what's already there.

---

*Submitted as part of WeThinkCode Generative AI Course — Exercise: Code Documentation*
