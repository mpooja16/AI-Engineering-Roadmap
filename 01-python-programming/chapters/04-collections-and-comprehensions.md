# Collections and Comprehensions

## What is it?
Python collections store groups of values with different access and uniqueness properties.

## Topics to learn
Lists, tuples, sets, dictionaries, slicing, iteration, sorting, comprehensions, and common methods.

## Engineering notes
Choose a list for ordered mutable sequences, tuple for fixed records, set for uniqueness/membership, and dict for key-value lookup.

## Example / mental model
```python
scores = {"Asha": 91, "Mina": 86}
passed = [name for name, score in scores.items() if score >= 80]
print(passed)
```

## Practice task
Create a word-frequency counter from a paragraph using a dictionary.

## Check your understanding
Which collection would you choose for fast membership checks, and why?

## Completion checklist
- [ ] I can explain this without reading the page.
- [ ] I implemented a small example.
- [ ] I tested at least one edge or failure case.
- [ ] I wrote down one limitation or trade-off.
