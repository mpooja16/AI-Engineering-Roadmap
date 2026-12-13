# OOP and Error Handling

## What is it?
Object-oriented programming groups data and behavior into objects. Exceptions represent errors that interrupt normal execution.

## Topics to learn
Classes, instances, attributes, methods, constructors, composition, inheritance, try/except/else/finally, custom exceptions.

## Engineering notes
Use composition when one object uses another. Catch only exceptions you can handle; do not silently ignore errors.

## Example / mental model
```python
class BankAccount:
    def __init__(self, owner: str, balance: float = 0):
        self.owner = owner
        self.balance = balance

    def deposit(self, amount: float) -> None:
        if amount <= 0:
            raise ValueError("Amount must be positive")
        self.balance += amount
```

## Practice task
Model a library book and borrowing workflow; validate invalid operations.

## Check your understanding
When is composition clearer than inheritance?

## Completion checklist
- [ ] I can explain this without reading the page.
- [ ] I implemented a small example.
- [ ] I tested at least one edge or failure case.
- [ ] I wrote down one limitation or trade-off.
