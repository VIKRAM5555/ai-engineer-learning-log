# NumPy

```python
import numpy as np
```

## Create
| Code | Gives |
|---|---|
| `np.array([1, 2, 3])` | array from a list |
| `np.zeros((2, 3))`, `np.ones(3)` | arrays of 0s or 1s |
| `np.arange(0, 10, 2)` | `[0 2 4 6 8]`, stop excluded |
| `np.linspace(0, 1, 5)` | 5 evenly spaced values, end included |
| `np.random.rand(2, 2)` | random decimals from 0 to 1 |
| `np.random.randint(0, 10, 5)` | 5 whole numbers, 0 to 9 |
| `np.random.seed(42)` | makes random numbers repeatable |

A seed is the fixed starting point of the random sequence. Same seed, same numbers.

## Shape and math
`b.shape` is `(rows, columns)`. Math applies to every element: `a * 2`, `a + a`, `a ** 2`.
`*` is element by element. `@` is matrix multiplication.

## Indexing: `b[rows, columns]`
Do the rows first, then the columns. The stop value is excluded.
```python
b[1, 2]       # one item
b[:, 0]       # all rows, column 0
b[1:, 2:]     # rows 1 to the end, columns 2 to the end
```

## Filtering
```python
a[a > 6]
a[(a > 6) & (a < 15)]
```

## `axis`
Name the operation first (`sum`, `max`, `mean`), then the direction.
- `axis=0`: top to bottom, one answer per column.
- `axis=1`: left to right, one answer per row.
- No axis: one single answer.

## Reshape and transpose
`reshape` fills the table row by row. `.T` swaps rows and columns.

## Views and copies
A slice is a view that shares memory with the original, so changing it changes the original.
Use `.copy()` to get an independent array.
