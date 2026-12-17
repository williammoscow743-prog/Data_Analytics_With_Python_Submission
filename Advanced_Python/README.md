# Advanced Python

A set of Jupyter notebooks covering intermediate/advanced Python control flow, loops, comprehensions, and functions — built around small, practical business examples (customer segmentation, store revenue, spend tiers).

## Contents

| Notebook | Topics |
|---|---|
| `Lesson_19_-_Advanced_Python_(Control_Flow_part_1).ipynb` | `if` / `elif` / `else`, comparison vs. assignment (`==` vs `=`), `and` / `or` logic, nested conditionals, `for` loops over lists, `range()` |
| `Lesson_20_-_Advanced_python_(Control_flow_part_2).ipynb` | `enumerate()`, `zip()`, looping over a pandas DataFrame, `while` loops, `break` and `continue` |
| `Lesson_21_-_Advanced_Python_(Control_Flow_part_3).ipynb` | List comprehensions (including conditional/ternary comprehensions), functions with default arguments, `return` vs. `print`, `lambda` functions, applying a function to a DataFrame column with `.apply()` |

## Getting started

**Requirements:** Python 3.x, Jupyter (Notebook or Lab), and `pandas` (used in a few examples).

```bash
pip install jupyter pandas
jupyter notebook
```

Then open any of the three `.ipynb` files and run the cells top to bottom — each notebook builds on the concepts before it, so Lesson 19 → 20 → 21 is the intended order.

## Notes

- Examples use realistic mini business scenarios (e.g. classifying customer spend into "High/Mid/Low Value", pairing store names with revenue) rather than abstract syntax demos.
- Each notebook mixes short markdown explanations with runnable code cells demonstrating the concept immediately after it's introduced.
