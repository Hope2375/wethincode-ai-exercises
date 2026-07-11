# Exercise 10: Using AI to Help with Testing - Task Priority Algorithm (JavaScript)
**Student:** Khanyisile  
**Course:** WeThinkCode Generative AI  
**Exercise:** Using AI to Help with Testing

---

## Function Used
**JavaScript `calculateTaskScore`, `sortTasksByImportance`, and `getTopPriorityTasks`** from the TaskManager project.

---

## Part 1: Understanding What to Test

### Exercise 1.1: Behavior Analysis

**What the function does:**
`calculateTaskScore` calculates a numerical score for a task based on:
- Priority weight (LOW=1, MEDIUM=2, HIGH=3, URGENT=4) × 10
- Due date proximity (overdue=+30, today=+20, ≤2 days=+15, ≤7 days=+10)
- Status (DONE=-50, REVIEW=-15)
- Tags (blocker/critical/urgent=+8)
- Recently updated (updated today=+5)

**Behaviors identified:**
- Priority is the base score multiplied by 10
- Due date factor only applies if task has a due date
- Score can go negative (e.g. DONE + LOW priority = 10 - 50 = -40)
- Unknown priority defaults to 0 via `|| 0`
- Tag check is case-sensitive ("blocker" matches but "Blocker" does not)

**Edge cases identified:**
- Task with no due date
- Overdue task
- Task due today
- Task with unknown/invalid priority
- DONE task with LOW priority (negative score)
- Task with no tags (empty array)
- Task with "blocker" tag
- Task updated today
- Multiple boosts combined (maximum possible score)

**5+ Test Cases:**

| # | Test Case | Expected Result |
|---|-----------|----------------|
| 1 | LOW priority, no due date, no tags | Score = 10 |
| 2 | URGENT priority, no due date, no tags | Score = 40 |
| 3 | Task overdue | Score += 30 |
| 4 | Task due today | Score += 20 |
| 5 | DONE task with LOW priority | Score = 10 - 50 = -40 |
| 6 | Task with "blocker" tag | Score += 8 |
| 7 | Task updated today | Score += 5 |
| 8 | URGENT + overdue + blocker tag + updated today | Score = 40 + 30 + 8 + 5 = 83 |

---

### Exercise 1.2: Test Planning

**Function responsibilities:**
- `calculateTaskScore` — Calculates a numerical score for a single task based on priority, due date, status, tags, and recent updates
- `sortTasksByImportance` — Takes a list of tasks and sorts them from highest to lowest score
- `getTopPriorityTasks` — Returns only the top N tasks (default 5) from the sorted list

**Test Checklist organized by priority:**

**High Priority (unit tests — test first):**
1. LOW priority task scores 10
2. URGENT priority task scores 40
3. Overdue task gets +30 boost
4. DONE task gets -50 reduction
5. `sortTasksByImportance` returns tasks highest score first

**Medium Priority (unit tests):**
6. Task due today gets +20 boost
7. Task due within 2 days gets +15 boost
8. Task due within 7 days gets +10 boost
9. "blocker" tag gets +8 boost
10. Recently updated task gets +5 boost
11. `getTopPriorityTasks` returns correct number of tasks

**Low Priority (edge case unit tests):**
12. Task with no due date scores correctly
13. Task with empty tags array doesn't crash
14. Score can go negative (DONE + LOW priority = -40)
15. Unknown priority gives score of 0
16. `getTopPriorityTasks` with fewer tasks than limit returns all tasks
17. `sortTasksByImportance` doesn't modify original array

**Integration tests:**
18. All three functions work correctly together on a mixed task list

**Test dependencies:**
- `sortTasksByImportance` depends on `calculateTaskScore` working correctly
- `getTopPriorityTasks` depends on both `calculateTaskScore` and `sortTasksByImportance`

---

## Part 2: Improving a Single Test

### Exercise 2.1: Writing Your First Test

**Simple initial test:**
```javascript
test('calculateTaskScore returns a number', () => {
    const task = {
        priority: TaskPriority.LOW,
        dueDate: null,
        status: TaskStatus.PENDING,
        tags: [],
        updatedAt: new Date('2020-01-01')
    };
    expect(typeof calculateTaskScore(task)).toBe('number');
});
```

**Problem with this test:**
- Only checks that a number is returned — not what number
- Doesn't verify any actual behavior
- Checks implementation type rather than behavior

**Improved test:**
```javascript
test('LOW priority task with no due date, no tags should score 10', () => {
    // Arrange
    const task = {
        priority: TaskPriority.LOW,
        dueDate: null,
        status: TaskStatus.PENDING,
        tags: [],
        updatedAt: new Date('2020-01-01') // old date — no recent update boost
    };

    // Act
    const score = calculateTaskScore(task);

    // Assert
    expect(score).toBe(10); // LOW(1) × 10 = 10, no other factors apply
});
```

**Why this is better:**
- Tests specific behavior, not just type
- Clear arrange/act/assert structure
- Comment explains exactly why score should be 10
- Another developer can understand the test without reading the function

---

### Exercise 2.2: Learning From Examples (Due Date Calculation)

**Pseudocode test idea:**
```
// Test that overdue tasks get +30
create a task with due date in the past
calculate score
expect score to include +30
```

**Comprehensive due date test:**
```javascript
describe('calculateTaskScore - due date calculations', () => {

    const baseTask = {
        priority: TaskPriority.LOW, // base score = 10
        status: TaskStatus.PENDING,
        tags: [],
        updatedAt: new Date('2020-01-01') // old — no recent update boost
    };

    test('overdue task should add 30 to score', () => {
        const task = {
            ...baseTask,
            dueDate: new Date(Date.now() - 2 * 24 * 60 * 60 * 1000) // 2 days ago
        };
        expect(calculateTaskScore(task)).toBe(40); // 10 + 30
    });

    test('task due today should add 20 to score', () => {
        const task = {
            ...baseTask,
            dueDate: new Date() // today
        };
        expect(calculateTaskScore(task)).toBe(30); // 10 + 20
    });

    test('task due in 2 days should add 15 to score', () => {
        const task = {
            ...baseTask,
            dueDate: new Date(Date.now() + 2 * 24 * 60 * 60 * 1000)
        };
        expect(calculateTaskScore(task)).toBe(25); // 10 + 15
    });

    test('task due in 7 days should add 10 to score', () => {
        const task = {
            ...baseTask,
            dueDate: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000)
        };
        expect(calculateTaskScore(task)).toBe(20); // 10 + 10
    });

    test('task with no due date should not add any due date score', () => {
        const task = { ...baseTask, dueDate: null };
        expect(calculateTaskScore(task)).toBe(10); // 10 only
    });
});
```

---

## Part 3: Test-Driven Development Practice

### Exercise 3.1: TDD for New Feature (Assigned User Score Boost +12)

**Step 1 — Write failing test first:**
```javascript
test('task assigned to current user should get +12 score boost', () => {
    const task = {
        priority: TaskPriority.LOW, // base = 10
        dueDate: null,
        status: TaskStatus.PENDING,
        tags: [],
        updatedAt: new Date('2020-01-01'),
        assignedTo: 'current_user' // new field
    };
    const currentUserId = 'current_user';
    expect(calculateTaskScore(task, currentUserId)).toBe(22); // 10 + 12
});
```

**Step 2 — Minimal code to make it pass:**
```javascript
function calculateTaskScore(task, currentUserId = null) {
    // ... existing code ...

    // New feature: boost for tasks assigned to current user
    if (currentUserId && task.assignedTo === currentUserId) {
        score += 12;
    }

    return score;
}
```

**Step 3 — Next test (refactor check):**
```javascript
test('task NOT assigned to current user should not get boost', () => {
    const task = {
        priority: TaskPriority.LOW,
        dueDate: null,
        status: TaskStatus.PENDING,
        tags: [],
        updatedAt: new Date('2020-01-01'),
        assignedTo: 'other_user'
    };
    expect(calculateTaskScore(task, 'current_user')).toBe(10); // no boost
});

test('task with no assignee should not get boost', () => {
    const task = {
        priority: TaskPriority.LOW,
        dueDate: null,
        status: TaskStatus.PENDING,
        tags: [],
        updatedAt: new Date('2020-01-01'),
        assignedTo: null
    };
    expect(calculateTaskScore(task, 'current_user')).toBe(10); // no boost
});
```

---

### Exercise 3.2: TDD for Bug Fix (Days Since Update Calculation)

**Step 1 — Write test to reproduce the bug:**
```javascript
test('task updated today should get +5 boost', () => {
    const task = {
        priority: TaskPriority.LOW,
        dueDate: null,
        status: TaskStatus.PENDING,
        tags: [],
        updatedAt: new Date() // updated right now
    };
    expect(calculateTaskScore(task)).toBe(15); // 10 + 5
});
```

**Step 2 — Fixed code:**
```javascript
// BUGGY
const daysSinceUpdate = Math.floor((now - updatedAt) / (1000 * 60 * 60 * 24));

// FIXED — more reliable using date difference
const daysSinceUpdate = Math.floor(
    (now.setHours(0,0,0,0) - updatedAt.setHours(0,0,0,0)) / (1000 * 60 * 60 * 24)
);
```

**Step 3 — Regression test:**
```javascript
test('task updated yesterday should NOT get +5 boost', () => {
    const yesterday = new Date(Date.now() - 24 * 60 * 60 * 1000);
    const task = {
        priority: TaskPriority.LOW,
        dueDate: null,
        status: TaskStatus.PENDING,
        tags: [],
        updatedAt: yesterday
    };
    expect(calculateTaskScore(task)).toBe(10); // no boost
});
```

---

## Part 4: Integration Testing

### Exercise 4.1: Testing the Full Workflow

```javascript
describe('Task Priority Workflow Integration Test', () => {

    test('getTopPriorityTasks returns correct top tasks in correct order', () => {
        // Arrange — create tasks with known scores
        const tasks = [
            {
                id: 1,
                priority: TaskPriority.LOW,       // score = 10
                dueDate: null,
                status: TaskStatus.PENDING,
                tags: [],
                updatedAt: new Date('2020-01-01')
            },
            {
                id: 2,
                priority: TaskPriority.URGENT,    // score = 40 + 30 = 70 (overdue)
                dueDate: new Date(Date.now() - 2 * 24 * 60 * 60 * 1000),
                status: TaskStatus.PENDING,
                tags: [],
                updatedAt: new Date('2020-01-01')
            },
            {
                id: 3,
                priority: TaskPriority.HIGH,      // score = 30 + 8 = 38 (blocker tag)
                dueDate: null,
                status: TaskStatus.PENDING,
                tags: ['blocker'],
                updatedAt: new Date('2020-01-01')
            },
            {
                id: 4,
                priority: TaskPriority.MEDIUM,    // score = 20 - 50 = -30 (DONE)
                dueDate: null,
                status: TaskStatus.DONE,
                tags: [],
                updatedAt: new Date('2020-01-01')
            },
            {
                id: 5,
                priority: TaskPriority.HIGH,      // score = 30 + 20 = 50 (due today)
                dueDate: new Date(),
                status: TaskStatus.PENDING,
                tags: [],
                updatedAt: new Date('2020-01-01')
            }
        ];

        // Act
        const topTasks = getTopPriorityTasks(tasks, 3);

        // Assert
        expect(topTasks).toHaveLength(3);
        expect(topTasks[0].id).toBe(2); // score 70 — highest
        expect(topTasks[1].id).toBe(5); // score 50 — second
        expect(topTasks[2].id).toBe(3); // score 38 — third
    });

    test('sortTasksByImportance does not modify original array', () => {
        const tasks = [
            { priority: TaskPriority.LOW, dueDate: null, status: TaskStatus.PENDING, tags: [], updatedAt: new Date('2020-01-01') },
            { priority: TaskPriority.URGENT, dueDate: null, status: TaskStatus.PENDING, tags: [], updatedAt: new Date('2020-01-01') }
        ];
        const originalOrder = [...tasks];
        sortTasksByImportance(tasks);
        expect(tasks).toEqual(originalOrder); // original array unchanged
    });

    test('getTopPriorityTasks with fewer tasks than limit returns all tasks', () => {
        const tasks = [
            { priority: TaskPriority.LOW, dueDate: null, status: TaskStatus.PENDING, tags: [], updatedAt: new Date('2020-01-01') },
            { priority: TaskPriority.MEDIUM, dueDate: null, status: TaskStatus.PENDING, tags: [], updatedAt: new Date('2020-01-01') }
        ];
        const topTasks = getTopPriorityTasks(tasks, 5);
        expect(topTasks).toHaveLength(2); // only 2 tasks available
    });
});
```

---

## Reflection

### What I learned about testing through this exercise:

**1. Test behavior, not implementation**
The first simple test only checked that the function returned a number — not what number. A good test verifies specific, expected behavior with exact values.

**2. Arrange/Act/Assert structure makes tests readable**
Organizing tests into three clear sections (set up data → run function → check result) makes it easy for anyone to understand what is being tested and why.

**3. TDD forces you to think before you code**
Writing a failing test first meant I had to clearly define what the new feature should do before writing any implementation — this led to cleaner, more focused code.

**4. Integration tests catch problems unit tests miss**
Individual functions can pass all their unit tests but still fail when working together. Integration tests verify the complete workflow works end to end.

**5. Edge cases matter most**
The most interesting bugs hide in edge cases — tasks with no due date, empty tag arrays, negative scores, fewer tasks than the limit. These are the scenarios most likely to cause real-world failures.

---

*Submitted as part of WeThinkCode Generative AI Course — Exercise: Using AI to Help with Testing*
