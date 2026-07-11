# Exercise 9: AI Solution Verification Challenge - Buggy Sorting Function (JavaScript)
**Student:** Khanyisile  
**Course:** WeThinkCode Generative AI  
**Exercise:** AI Solution Verification Challenge

---

## Scenario Chosen
**Buggy sorting function** — JavaScript mergeSort with a subtle infinite loop bug

---

## Original Buggy Code

```javascript
function mergeSort(arr) {
  if (arr.length <= 1) return arr;
  const mid = Math.floor(arr.length / 2);
  const left = mergeSort(arr.slice(0, mid));
  const right = mergeSort(arr.slice(mid));
  return merge(left, right);
}

function merge(left, right) {
  let result = [];
  let i = 0;
  let j = 0;
  while (i < left.length && j < right.length) {
    if (left[i] < right[j]) {
      result.push(left[i]);
      i++;
    } else {
      result.push(right[j]);
      j++;
    }
  }
  // Bug: Only one of these loops will execute
  while (i < left.length) {
    result.push(left[i]);
    j++; // Bug: incrementing j instead of i
  }
  while (j < right.length) {
    result.push(right[j]);
    j++;
  }
  return result;
}
```

---

## Bug Identified

**Location:** Inside the `merge` function, in the while loop that handles remaining left array elements.

**The Bug:**
```javascript
while (i < left.length) {
    result.push(left[i]);
    j++; // ❌ incrementing j instead of i — causes infinite loop!
}
```

**Why it causes an infinite loop:**
```
left = [1, 3, 5]
i = 0, j = 5 (already past right array)

Loop condition: i < left.length → 0 < 3 → true
result.push(left[0]) → pushes 1
j++ → j becomes 6

Loop condition: i < left.length → 0 < 3 → STILL true
result.push(left[0]) → pushes 1 AGAIN
j++ → j becomes 7

... runs forever, pushing left[0] infinitely
```

Since `i` never changes, `i < left.length` is always true — the loop never ends.

---

## Fixed Solution

```javascript
function mergeSort(arr) {
    if (arr.length <= 1) return arr;
    const mid = Math.floor(arr.length / 2);
    const left = mergeSort(arr.slice(0, mid));
    const right = mergeSort(arr.slice(mid));
    return merge(left, right);
}

function merge(left, right) {
    let result = [];
    let i = 0;
    let j = 0;

    while (i < left.length && j < right.length) {
        if (left[i] < right[j]) {
            result.push(left[i]);
            i++;
        } else {
            result.push(right[j]);
            j++;
        }
    }

    // Fixed: increment i, not j
    while (i < left.length) {
        result.push(left[i]);
        i++; // ✅ fixed
    }

    while (j < right.length) {
        result.push(right[j]);
        j++;
    }

    return result;
}
```

---

## Alternative Approaches

**Alternative 1 — Using concat (simpler):**
```javascript
function merge(left, right) {
    let result = [];
    let i = 0;
    let j = 0;

    while (i < left.length && j < right.length) {
        if (left[i] <= right[j]) {
            result.push(left[i++]);
        } else {
            result.push(right[j++]);
        }
    }

    return result.concat(left.slice(i)).concat(right.slice(j));
}
```

**Alternative 2 — Using spread operator (most concise):**
```javascript
function merge(left, right) {
    let result = [];
    let i = 0;
    let j = 0;

    while (i < left.length && j < right.length) {
        if (left[i] <= right[j]) {
            result.push(left[i++]);
        } else {
            result.push(right[j++]);
        }
    }

    return [...result, ...left.slice(i), ...right.slice(j)];
}
```

---

## Three Verification Strategies Applied

| Strategy | What it means | What we did |
|----------|--------------|-------------|
| Collaborative Solution Verification | Verify the AI's fix is correct | Traced through the infinite loop manually to confirm the bug |
| Learning Through Alternative Approaches | Explore other ways to solve it | Found 2 cleaner alternatives using `concat` and spread operator |
| Developing a Critical Eye | Question and test the solution | Verified that alternative approaches correctly handled both left and right remaining elements |

---

## Reflection Questions

### How did your confidence in the solution change after verification?
My confidence increased significantly after verification. Before tracing through the code manually, I understood that `j++` was wrong, but I wasn't fully sure why it caused an infinite loop. After tracing through the execution step by step — seeing that `i` never changed so the loop condition `i < left.length` was always true — I was completely confident the fix was correct.

### What aspects of the AI solution required the most scrutiny?
The alternative approaches using `concat` and the spread operator required the most scrutiny. While they looked cleaner and shorter, I needed to verify that `left.slice(i)` and `right.slice(j)` correctly captured the remaining elements in both cases — not just when the left array had leftovers, but also when the right array did.

### Which verification technique was most valuable for your specific problem?
Collaborative Solution Verification was most valuable here — specifically, manually tracing through the infinite loop step by step to confirm the bug. The AI identified the fix quickly, but tracing through it myself (seeing `i` stay at 0 while `j` kept incrementing) gave me a much deeper understanding of why the bug caused an infinite loop rather than just a wrong result.

---

*Submitted as part of WeThinkCode Generative AI Course — Exercise: AI Solution Verification Challenge*
