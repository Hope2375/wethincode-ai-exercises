# Exercise 7: Error Diagnosis Challenge - Off by One Error (Python)
**Student:** Khanyisile  
**Course:** WeThinkCode Generative AI  
**Exercise:** Error Diagnosis Challenge

---

## Error Scenario Chosen
**Scenario 1: Off by One Error (Python)** — IndexError in a stock inventory management system

---

## Original Error

```
Traceback (most recent call last):
  File "/home/user/projects/inventory/stock_manager.py", line 25, in <module>
    main()
  File "/home/user/projects/inventory/stock_manager.py", line 17, in main
    print_inventory_report(items)
  File "/home/user/projects/inventory/stock_manager.py", line 10, in print_inventory_report
    for i in range(len(items)):
      print(f"Item {i+1}: {items[i]['name']} - Quantity: {items[i]['quantity']}")
IndexError: list index out of range
```

---

## Error Analysis: IndexError

### Error Description
`IndexError: list index out of range` means that the position in the list that you are trying to access doesn't exist.

For example, if a list has 3 items, valid positions are 0, 1, and 2. If the code tries to access position 3, Python raises an IndexError because there is no item at that position.

### Root Cause
The list is being modified during iteration. Even though `range(len(items))` looks mathematically correct at the start of the loop, if items are removed from the `items` list mid-loop (using `.pop()`, `.remove()`, or reassignment), the list shrinks but the loop range stays the same. By the time the loop reaches the last index, the list is shorter than expected and `items[i]` fails.

In an inventory system like this one, the most likely cause is that somewhere in `main()` — before or during the call to `print_inventory_report` — items are being removed from the list (e.g. filtering out out-of-stock items), causing the mismatch between the loop range and the actual list size.

### Solution
To fix this error, avoid modifying the list while iterating over it. The safest fix is to loop over a copy of the list instead of the original:

```python
for item in items.copy():
    print(f"Item: {item['name']} - Quantity: {item['quantity']}")
```

Alternatively, if items need to be removed, collect them separately and remove them after the loop finishes:

```python
items_to_remove = []
for item in items:
    if item['quantity'] == 0:
        items_to_remove.append(item)
for item in items_to_remove:
    items.remove(item)
```

### Learning Points
- Never modify a list while iterating over it — always loop over a copy if the original might change
- When an `IndexError` occurs on a loop that looks mathematically correct, look outside the loop for where the list might be getting modified
- In inventory or data management systems, separate the "reading" and "modifying" of lists into different steps to avoid accidental mutations
- Always check what happens to your data **before** it reaches a function, not just inside the function itself

---

## Reflection Questions

### How did the AI prompts help you identify the root cause?
The AI helped confirm that the loop itself was mathematically correct, and redirected my attention to what was happening outside the loop — specifically, whether the list was being modified before or during the call to `print_inventory_report`. This was a key insight I wouldn't have found by only looking at the error line itself.

### What was most challenging about diagnosing this error?
The most challenging part was that the loop code looked perfectly fine on its own — `range(len(items))` should always produce valid indexes. The bug was hidden elsewhere in the code, which made it harder to spot just by reading the traceback.

### What strategies would you use in future to debug similar errors?
- Read the full traceback from top to bottom, not just the last line
- When a loop's range looks correct but still throws an IndexError, look for list modifications happening elsewhere in the code
- Use `items.copy()` when iterating over lists that might be modified
- Separate data reading and data modification into clearly distinct steps

---

*Submitted as part of WeThinkCode Generative AI Course — Exercise: Error Diagnosis Challenge*
