# ☕📖 Bookstore Lab

A small Python project where I model two things you'd find in a cozy bookstore: a **book** and a **coffee**.

## What it does

**Book** 📖

- Needs a `title` and a `page_count`
- `page_count` has to be a number, otherwise it tells you off
- `turn_page()` flips the page for you

**Coffee** ☕

- Needs a `size` (Small, Medium or Large) and a `price`
- Any other size gets rejected with a message
- `tip()` says thanks and adds 1 to the price

## Try it

```python
from lib.book import Book
from lib.coffee import Coffee

book = Book("Things Fall Apart", 209)
book.turn_page()

latte = Coffee("Medium", 4)
latte.tip()
print(latte.price)  # 5
```

## Tests

Run all the tests with:

```bash
pytest
```

All 7 pass:

![tests passing](image.png)

## What I learned

Classes bundle data and actions together, and `@property` setters let me check a value before saving it.

_By Eugene Osano Ogero_
