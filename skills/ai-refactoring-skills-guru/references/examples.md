# Worked examples

## Guard clauses without changing behavior
Before:
```python
def ship(order):
    if order is not None:
        if order.total > 0:
            return dispatch(order)
        else:
            return "invalid total"
    else:
        return "no order"
```
After:
```python
def ship(order):
    if order is None:
        return "no order"
    if not (order.total > 0):  # not "<= 0": NaN must still be rejected
        return "invalid total"
    return dispatch(order)
```

## Characterization test before touching code
Record what the code does now, including odd results, then keep it green.
```python
CASES = [None, -1, 0, 0.01, float("nan")]
def snapshot(fn, make):
    return [repr(fn(make(c))) for c in CASES]
```
Run `snapshot` on the old version, save the output, and compare after each step.
