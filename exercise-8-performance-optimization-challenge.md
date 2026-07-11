# Exercise 8: Performance Optimization Challenge - Slow Code Analysis (Python)
**Student:** Khanyisile  
**Course:** WeThinkCode Generative AI  
**Exercise:** Performance Optimization Challenge

---

## Scenario Chosen
**Scenario 1: Slow Code Analysis (Python)** — `find_product_combinations` function in an inventory management system

---

## Original Code with Performance Issue

```python
def find_product_combinations(products, target_price, price_margin=10):
    """
    Find all pairs of products where the combined price is within
    the target_price ± price_margin range.
    """
    results = []
    for i in range(len(products)):
        for j in range(len(products)):
            if i != j:
                product1 = products[i]
                product2 = products[j]
                combined_price = product1['price'] + product2['price']
                if (target_price - price_margin) <= combined_price <= (target_price + price_margin):
                    if not any(r['product1']['id'] == product2['id'] and
                               r['product2']['id'] == product1['id'] for r in results):
                        pair = {
                            'product1': product1,
                            'product2': product2,
                            'combined_price': combined_price,
                            'price_difference': abs(target_price - combined_price)
                        }
                        results.append(pair)
    results.sort(key=lambda x: x['price_difference'])
    return results
```

**Context:**
- Input size: 5,000+ products
- Current performance: ~25 seconds to run
- Impact: Makes the product recommendation page slow to load

---

## Performance Bottlenecks Identified

| Bottleneck | Description | Impact |
|-----------|-------------|--------|
| O(n²) nested loops | Two loops over 5000 products = 25,000,000 iterations | Very high |
| Duplicate check searches entire results list | Gets slower as results grow | High |
| Inner loop starts from 0 | Checks every pair twice (A,B) and (B,A) | Medium |
| Bounds not pre-calculated | Recalculates `target_price ± price_margin` every iteration | Low |

---

## Optimized Solution

```python
def find_product_combinations_optimized(products, target_price, price_margin=10):
    results = []
    seen_pairs = set()  # O(1) duplicate checking

    lower_bound = target_price - price_margin
    upper_bound = target_price + price_margin

    # Start j from i+1 to avoid duplicates and cut work in half
    for i in range(len(products)):
        for j in range(i + 1, len(products)):
            product1 = products[i]
            product2 = products[j]

            combined_price = product1['price'] + product2['price']

            if lower_bound <= combined_price <= upper_bound:
                pair_key = frozenset([product1['id'], product2['id']])

                if pair_key not in seen_pairs:
                    seen_pairs.add(pair_key)
                    results.append({
                        'product1': product1,
                        'product2': product2,
                        'combined_price': combined_price,
                        'price_difference': abs(target_price - combined_price)
                    })

    results.sort(key=lambda x: x['price_difference'])
    return results
```

---

## What Changed and Why

| Change | Original | Optimized | Benefit |
|--------|----------|-----------|---------|
| Inner loop start | `range(len(products))` | `range(i+1, len(products))` | Cuts iterations roughly in half |
| Duplicate check | Search entire results list | Set lookup using frozenset | O(n) → O(1) per check |
| Bounds check | Recalculated every iteration | Pre-calculated outside loop | Avoids repeating the same calculation millions of times |

---

## Performance Improvement

| Scenario | Original | Optimized |
|----------|----------|-----------|
| Total iterations | ~25,000,000 | ~12,500,000 |
| Duplicate check speed | Slower as results grow | Constant speed O(1) |
| Estimated execution time | ~25 seconds | Significantly faster |

---

## Key Concepts Learned

| Concept | Meaning |
|---------|---------|
| O(n²) complexity | Work grows quadratically with input size |
| Set lookup O(1) | Sets find items instantly, regardless of size |
| frozenset | An immutable set — perfect for pair keys since (A,B) = (B,A) |
| Pre-calculating bounds | Avoids repeating the same calculation millions of times |

---

## Reflection Questions

### How did the optimization change your understanding of the algorithm?
It changed my understanding of how nested loops work at scale. I knew loops repeated code, but I didn't realize that two nested loops over 5000 items would result in 25,000,000 iterations — and that this kind of O(n²) growth is a serious performance problem in real applications.

### What performance improvements were achieved? Were they significant enough to justify the changes?
The optimizations roughly cut the iterations in half (from 25,000,000 to ~12,500,000) by starting the inner loop from `i+1`, and made duplicate checking nearly instant by replacing the results list search with a set lookup. Yes, the changes are absolutely worth it — the original code took ~25 seconds, which would make a product recommendation page unusable.

### What did you learn about performance bottlenecks that you didn't know before?
I learned that performance bottlenecks aren't always obvious from reading the code. The duplicate check looked like a small, harmless line but was actually getting slower with every result added. I also learned the concept of O(n²) complexity — where work grows quadratically as input grows.

### How would you approach similar performance issues in the future?
I would look for nested loops first, since they are the most common cause of slow code. I'd also ask: "Does this work grow as the data grows?" If the answer is yes and it grows fast, it's worth optimizing before the data gets large.

### What tools or techniques would you use to identify similar issues proactively?
I would use Python's `time` module to measure execution time before and after changes, and also look into Python's `cProfile` tool which shows exactly which functions are taking the most time. Using sets instead of lists for lookups is also a technique I'd apply proactively going forward.

---

*Submitted as part of WeThinkCode Generative AI Course — Exercise: Performance Optimization Challenge*
