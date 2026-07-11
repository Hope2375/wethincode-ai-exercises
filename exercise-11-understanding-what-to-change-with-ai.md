# Exercise 11: Understanding What to Change with AI - Function Refactoring (Python)
**Student:** Khanyisile  
**Course:** WeThinkCode Generative AI  
**Exercise:** Understanding What to Change with AI

---

## Exercise Chosen
**Exercise 2: Function Refactoring (Python)** — `process_orders` function

---

## Original Code

```python
def process_orders(orders, inventory, customer_data):
    results = []
    total_revenue = 0
    error_orders = []

    for order in orders:
        item_id = order['item_id']
        quantity = order['quantity']
        customer_id = order['customer_id']

        if item_id not in inventory:
            error_orders.append({'order_id': order['order_id'], 'error': 'Item not in inventory'})
            continue

        if inventory[item_id]['quantity'] < quantity:
            error_orders.append({'order_id': order['order_id'], 'error': 'Insufficient quantity'})
            continue

        if customer_id not in customer_data:
            error_orders.append({'order_id': order['order_id'], 'error': 'Customer not found'})
            continue

        price = inventory[item_id]['price'] * quantity

        if customer_data[customer_id]['premium']:
            price = price * 0.9

        inventory[item_id]['quantity'] -= quantity

        shipping = 0
        if customer_data[customer_id]['location'] == 'domestic':
            if price < 50:
                shipping = 5.99
        else:
            shipping = 15.99

        tax = price * 0.08
        final_price = price + shipping + tax
        total_revenue += final_price

        result = {
            'order_id': order['order_id'],
            'item_id': item_id,
            'quantity': quantity,
            'customer_id': customer_id,
            'price': price,
            'shipping': shipping,
            'tax': tax,
            'final_price': final_price
        }

        results.append(result)

    return {
        'processed_orders': results,
        'error_orders': error_orders,
        'total_revenue': total_revenue
    }
```

---

## Prompt Applied
**Prompt 2: Function Refactoring**

*"I have a function that I think is doing too much. Please help me refactor it by: 1. Identifying the different responsibilities this function has. 2. Suggesting how to break it into smaller, focused functions. 3. Improving the organization and flow of the code. 4. Pointing out any other issues you notice. What this function should do: Process customer orders by validating inventory and customer data, calculating prices with discounts, shipping and tax, updating inventory, and tracking total revenue."*

---

## Analysis

### 1. Responsibilities Identified

| Responsibility | Detail |
|---------------|--------|
| Validating order | Checks item exists, quantity available, customer exists |
| Calculating price | Base price x quantity + premium discount |
| Updating inventory | Deducts ordered quantity from stock |
| Calculating shipping | Based on customer location and order price |
| Calculating tax | 8% of price |
| Building result object | Assembles order result dictionary |
| Tracking revenue | Adds final price to total |

### 2. Issues Noticed

| Issue | Detail |
|-------|--------|
| Tax rate hardcoded | 0.08 should be a constant TAX_RATE = 0.08 |
| Discount rate hardcoded | 0.9 should be PREMIUM_DISCOUNT = 0.9 |
| Free shipping threshold hardcoded | 50 should be FREE_SHIPPING_THRESHOLD = 50 |
| No docstrings | Functions need documentation |
| Inventory mutation | Should be made explicit in its own function |

---

## Refactored Code

```python
# Constants
TAX_RATE = 0.08
PREMIUM_DISCOUNT = 0.9
FREE_SHIPPING_THRESHOLD = 50
DOMESTIC_SHIPPING = 5.99
INTERNATIONAL_SHIPPING = 15.99


def validate_order(order, inventory, customer_data):
    """Check if order can be processed. Returns error message or None."""
    item_id = order['item_id']
    quantity = order['quantity']
    customer_id = order['customer_id']

    if item_id not in inventory:
        return 'Item not in inventory'
    if inventory[item_id]['quantity'] < quantity:
        return 'Insufficient quantity'
    if customer_id not in customer_data:
        return 'Customer not found'
    return None


def calculate_price(item_id, quantity, customer_id, inventory, customer_data):
    """Calculate price after applying premium customer discount."""
    price = inventory[item_id]['price'] * quantity
    if customer_data[customer_id]['premium']:
        price *= PREMIUM_DISCOUNT
    return price


def calculate_shipping(price, customer_id, customer_data):
    """Calculate shipping cost based on customer location and order price."""
    if customer_data[customer_id]['location'] == 'domestic':
        return DOMESTIC_SHIPPING if price < FREE_SHIPPING_THRESHOLD else 0
    return INTERNATIONAL_SHIPPING


def calculate_tax(price):
    """Calculate tax at 8%."""
    return price * TAX_RATE


def update_inventory(inventory, item_id, quantity):
    """Deduct ordered quantity from inventory."""
    inventory[item_id]['quantity'] -= quantity


def build_order_result(order, price, shipping, tax):
    """Build the result dictionary for a processed order."""
    return {
        'order_id': order['order_id'],
        'item_id': order['item_id'],
        'quantity': order['quantity'],
        'customer_id': order['customer_id'],
        'price': price,
        'shipping': shipping,
        'tax': tax,
        'final_price': price + shipping + tax
    }


def process_orders(orders, inventory, customer_data):
    """Process all orders, updating inventory and tracking revenue."""
    results = []
    error_orders = []
    total_revenue = 0

    for order in orders:
        error = validate_order(order, inventory, customer_data)
        if error:
            error_orders.append({
                'order_id': order['order_id'],
                'error': error
            })
            continue

        item_id = order['item_id']
        quantity = order['quantity']
        customer_id = order['customer_id']

        price = calculate_price(item_id, quantity, customer_id, inventory, customer_data)
        shipping = calculate_shipping(price, customer_id, customer_data)
        tax = calculate_tax(price)

        update_inventory(inventory, item_id, quantity)

        result = build_order_result(order, price, shipping, tax)
        total_revenue += result['final_price']
        results.append(result)

    return {
        'processed_orders': results,
        'error_orders': error_orders,
        'total_revenue': total_revenue
    }
```

---

## Improvements Summary

| Before | After |
|--------|-------|
| One massive function (60+ lines) | 7 small focused functions |
| Comments explaining what code does | Function names explain themselves |
| Hard to test price calculation alone | Each function independently testable |
| Validation mixed with calculation | Validation separated from calculation |
| Magic numbers (0.08, 0.9, 50) | Named constants |
| No docstrings | All functions documented |

---

## Reflection Questions

### Which prompting strategy did you find most useful? Why?
Prompt 2 (Function Refactoring) was the most useful because it directly addressed the core problem — the function was doing too many things at once. By asking the AI to identify responsibilities and suggest smaller functions, it produced actionable improvements rather than just stylistic changes.

### What kinds of improvements did the AI suggest that you might not have thought of?
The AI suggested extracting hardcoded values like 0.08 (tax rate), 0.9 (premium discount), and 50 (free shipping threshold) into named constants. This wasn't something I initially noticed — I was focused on breaking down the function, not on the magic numbers hidden inside it.

### Were there any suggestions the AI made that you disagreed with? Why?
No — all the suggested refactoring made the code clearer and more maintainable. Each extracted function had a single clear purpose and a descriptive name, making the overall process_orders function much easier to read and follow.

### How might you adapt these prompts for your specific codebase or tech stack?
I would use Prompt 2 whenever I notice a function growing too long or handling too many things at once. For my Flutter notes app, I could apply it to any function that handles both UI logic and database operations at the same time — those should always be separated.

### What safeguards would you put in place before applying AI-suggested refactoring to production code?
I would make sure existing tests pass before refactoring, write new tests for each extracted function, review every change manually before committing, and test the refactored code with real data to confirm behavior hasn't changed.

---

*Submitted as part of WeThinkCode Generative AI Course — Exercise: Understanding What to Change with AI*
