# pandas

```python
import pandas as pd
```

A **DataFrame** is a table with named columns and a row index. A **Series** is one column.

## Load and look
```python
df = pd.read_csv("data.csv")
df.shape        # (rows, columns)
df.head()       # first rows
df.info()       # types and missing counts
df.describe()   # quick statistics
```

## Select
| Code | Gives |
|---|---|
| `df["age"]` | one column |
| `df[["name", "age"]]` | several columns (double brackets) |
| `df.iloc[0:2]` | rows by position, end excluded |
| `df.loc[1, "name"]` | row by label and column by name, end included on slices |

## Filter
```python
df[df["age"] > 28]
df[(df["age"] > 25) & (df["city"] == "Pune")]
```
Use `&` and `|` with brackets around each rule.

## Change
```python
df["bonus"] = df["salary"] * 0.1
df.sort_values("salary", ascending=False)
```

## Summaries and groups
```python
df["age"].mean()
df["city"].value_counts()
df.groupby("city")["salary"].mean()   # one average per city
```

## Missing values
`df.isna().sum()` counts them. `df.dropna()` removes rows. `df.fillna(0)` fills them.

## Drop and copy
`df.drop("bonus", axis=1)` removes a column. `axis=0` is rows, `axis=1` is columns.
Most methods return a new table, so assign it back to keep the change: `df = df.drop(...)`.
`df2 = df.copy()` makes a separate table.

## To NumPy
`df[["age", "salary"]].to_numpy()` gives an array for ML libraries.
