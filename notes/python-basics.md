# Python basics

## Core ideas
- **Variable:** a name for a value. `width += 7` means `width = width + 7`.
- **Types:** `str`, `int`, `float`, `bool`. `/` always gives a float.
- **`input()`** always returns a string, so convert with `int(...)` or `float(...)`.
- **f-string:** `f"Hello {first} {last}"`.

## Lists, tuples, sets, dicts
| Type | Brackets | Notes |
|---|---|---|
| list | `[ ]` | ordered, changeable, index from 0 |
| tuple | `( )` | ordered, cannot change |
| set | `{ }` | no duplicates, unordered |
| dict | `{k: v}` | look up by key |

List methods: `append`, `insert`, `remove` (by value), `pop` (by index), `sort`, `reverse`.
Slicing: `a[1:4]` stops before 4. `a[::-1]` reverses. `a[-1]` is the last item.

## Control flow
```python
if grade >= 90: ...
elif grade >= 80: ...
else: ...

for x in range(1, 4): ...   # 1, 2, 3 (stop excluded)
while x < 10: ...           # change x inside, or it never stops
```
`break` leaves the loop. `continue` skips to the next item.

## Functions
```python
def area(w, l=5):      # l has a default
    return w * l       # return hands the value back
```
- `print` shows a value. `return` gives it back so you can store it.
- No `return` means the function gives back `None`.
- `*args` collects extra values into a tuple. `**kwargs` collects named values into a dict.

## Comprehensions
```python
[x * 2 for x in range(6) if x % 2 == 1]   # [2, 6, 10]
```

## Classes
```python
class Wallet:
    def __init__(self, money):
        self.money = money        # data stored on this object
    def spend(self, amount):
        self.money -= amount
```
Each object keeps its own data, and changes persist between method calls.

## Errors and copies
```python
try:
    x = int("abc")
except ValueError:
    x = 0
```
`b = a` makes a second name for the same list. Use `a.copy()` for a real copy.
