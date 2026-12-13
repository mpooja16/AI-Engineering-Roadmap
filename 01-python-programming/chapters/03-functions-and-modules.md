# Functions and Modules

## What is it?
Functions package reusable behavior behind a name and optional parameters. Modules organize code across files.

## Topics to learn
Parameters, arguments, return values, default arguments, scope, imports, packages, and main guards.

## Engineering notes
Prefer explicit return values over hidden global state. Avoid mutable default arguments.

## Example / mental model
```python
def calculate_total(prices: list[float]) -> float:
    return sum(prices)

if __name__ == "__main__":
    print(calculate_total([10.0, 12.5]))
```

## Practice task
Split a small expense tracker into input, calculation, and storage modules.

## Check your understanding
Can you explain parameters versus arguments and why a function should have one clear responsibility?

## Completion checklist
- [ ] I can explain this without reading the page.
- [ ] I implemented a small example.
- [ ] I tested at least one edge or failure case.
- [ ] I wrote down one limitation or trade-off.
