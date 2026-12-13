# Control Flow

## What is it?
Control flow determines which statements execute and how often.

## Topics to learn
Study if/elif/else, for loops, while loops, range, break, continue, and nested control flow.

## Engineering notes
Avoid deeply nested conditions. Prefer clear early returns in functions and avoid infinite loops.

## Example / mental model
```python
score = 82
if score >= 90:
    grade = "A"
elif score >= 75:
    grade = "B"
else:
    grade = "C"
print(grade)
```

## Practice task
Build a number guessing game with a limited number of attempts.

## Check your understanding
Can you trace a loop by hand and explain its stopping condition?

## Completion checklist
- [ ] I can explain this without reading the page.
- [ ] I implemented a small example.
- [ ] I tested at least one edge or failure case.
- [ ] I wrote down one limitation or trade-off.
