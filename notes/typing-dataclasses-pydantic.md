# Typing, dataclasses and Pydantic

Why it matters for AI work: apps pass structured data around (LLM replies, API requests, tool inputs). Types make code readable, and Pydantic validates data before it breaks something.

## 1. Type hints
Labels that say what type a value should be.

```python
name: str = "Asha"
scores: list[int] = [90, 85]
marks: dict[str, int] = {"maths": 90}
email: str | None = None          # a string OR None

def add(a: int, b: int = 0) -> int:   # -> int is the return type
    return a + b
```

Python does not enforce hints at run time. `add("2", "3")` still runs and gives `"23"`. Hints are for readers and tools like `mypy`.

## 2. Dataclasses
A short way to make a class that holds data. Python writes `__init__`, `__repr__` and `__eq__` for you.

```python
from dataclasses import dataclass, field

@dataclass
class User:
    name: str
    age: int
    tags: list[str] = field(default_factory=list)
```

- Fields without a default come before fields with one.
- A list or dict default needs `field(default_factory=list)`.
- `@dataclass(frozen=True)` makes the object unchangeable.
- A dataclass does not validate types: `User("Asha", "abc")` works.

## 3. Pydantic (v2)
Models that check and convert data when you create them.

```python
from pydantic import BaseModel, Field, ValidationError

class User(BaseModel):
    name: str
    age: int = Field(ge=0, le=120)
    email: str | None = None

User(name="Asha", age="25")    # "25" is converted to 25
User(name="Asha", age="abc")   # raises ValidationError
```

| Code | Does |
|---|---|
| `user.model_dump()` | model to dict |
| `user.model_dump_json()` | model to JSON string |
| `User.model_validate(data)` | dict to checked model |
| `User.model_validate_json(text)` | JSON string to checked model |
| `User.model_json_schema()` | JSON schema of the model |

## Where it shows up
- Structured LLM output: `Reply.model_validate_json(text)`, retry on `ValidationError`.
- Tool calling: `model_json_schema()` gives the schema to send to the model.
- FastAPI uses Pydantic models to check every request.

## Rules to remember
1. Type hints do not stop wrong values.
2. A dataclass saves boilerplate but does not validate.
3. Pydantic validates and converts, and raises `ValidationError` when data is bad.
4. A list or dict default in a dataclass needs `field(default_factory=...)`.
5. Use Pydantic for anything coming from outside your code.
