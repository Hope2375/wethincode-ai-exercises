# Exercise 3: Algorithm Deconstruction Challenge - Task List Merging (Two-Way Sync)
**Student:** Khanyisile  
**Course:** WeThinkCode Generative AI  
**Exercise:** Algorithm Deconstruction Challenge

---

## Algorithm Chosen
**Task List Merging (Two-Way Sync)** — `task_list_merge.py`, specifically the `merge_task_lists` and `resolve_task_conflict` functions.

---

## My Understanding

### Overall Purpose
`merge_task_lists(local_tasks, remote_tasks)` merges two task lists with conflict resolution, combining tasks from a local source and a remote source into one synced list.

### Step-by-step breakdown

**1. Combining task IDs**
```python
all_task_ids = set(local_tasks.keys()) | set(remote_tasks.keys())
```
This combines all task IDs from both local and remote into a single set, with the `|` (union) operator automatically removing duplicates.

**2. Three cases for each task ID:**

| Case | Condition | Action |
|------|-----------|--------|
| Case 1 | Task exists only locally | Added to remote (`to_create_remote`) |
| Case 2 | Task exists only remotely | Added to local (`to_create_local`) |
| Case 3 | Task exists in both | Conflict resolved via `resolve_task_conflict` |

**3. Conflict resolution rules (`resolve_task_conflict`):**

| Field | Strategy |
|-------|---------|
| Title, description, priority, due_date | **Last write wins** — whichever side has the newer `updated_at` timestamp |
| Status | **Completed always wins** — if either side is marked "done," that overrides the newer-timestamp rule |
| Tags | **Combined as a union** — tags from both sides are kept, nothing is lost |

---

## Diagram of the Merge Flow

```
local_tasks{}          remote_tasks{}
      \                      /
       \                    /
     all_task_ids = union of both ID sets
              |
   for each task_id:
              |
   ┌──────────┼──────────┐
   |          |           |
Only local  Only remote  In both
   |          |           |
Add to     Add to     resolve_task_conflict()
remote      local           |
                    ┌────────┼────────┐
                Last write   Completed   Tags
                wins (most   always wins  combined
                fields)                  (union)
```

---

## Insights Gained from AI Verification

I confirmed my understanding with AI and learned about additional edge cases and design considerations:

| Edge Case / Design Consideration | Insight |
|-----------------------------------|---------|
| Equal timestamps | The code uses `>` not `>=`, so if both timestamps are exactly equal, local is treated as the winner by default |
| Different non-done statuses | If neither task is "done" but statuses differ (e.g. pending vs in_progress), it falls back to last-write-wins |
| Return value | The function returns sync instructions (`to_create_remote`, `to_update_remote`, etc.), not just the merged data — this is more efficient since only changed tasks need to be pushed to each source |
| Deep copy | `copy.deepcopy(local_task)` prevents accidental changes to the original task object elsewhere in the program |
| completed_at handling | Only set explicitly when remote's "done" status wins; when local was already "done," the deep copy already preserves the correct value |

---

## Reflection Questions

### 1. How did the AI's explanation change your understanding of the algorithm?
I understood the main merge logic on my own, but the AI helped me notice edge cases I missed — like equal timestamps defaulting to local, and that the function returns sync instructions, not just merged data.

### 2. What aspects were still difficult to understand after the AI explanation?
The completed_at handling for the case where local status stays "done" was a bit subtle, but understanding the deep copy behavior cleared it up.

### 3. How would you explain this algorithm to another junior developer?
This function merges two task lists — one from your device, one from a server. If a task only exists on one side, it gets copied to the other. If it exists on both, the newest edit usually wins, except completed tasks always stay completed, and tags from both sides get combined instead of one replacing the other.

### 4. Did you test this understanding against AI?
Yes — I verified my understanding by asking AI to confirm the merge rules and explain any edge cases or design considerations I might have missed.

### 5. How might you improve the algorithm based on your understanding?
The "ties favor local" rule (using `>` instead of `>=`) could be risky — if two devices update a task at the exact same time, the remote change would be silently discarded even though it might contain important information. A safer approach might be to flag true ties for manual review instead of automatically picking local.

---

*Submitted as part of WeThinkCode Generative AI Course — Exercise: Algorithm Deconstruction Challenge*
