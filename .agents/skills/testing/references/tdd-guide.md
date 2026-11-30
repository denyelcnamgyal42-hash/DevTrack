# Red-Green-Refactor

These examples teach the workflow using an imaginary `sample_math` module. They
are not DevTrack functionality or an existing test suite. Commands assume pytest
is already available; do not install dependencies as part of reading this guide.

## Red: specify one observable outcome

Suppose the agreed behavior is that an average of an empty collection is zero.
Start with a test in an illustrative `test_sample_math.py`:

```python
from sample_math import average


def test_empty_average_is_zero() -> None:
    assert average([]) == 0.0
```

Run `uv run pytest test_sample_math.py -q`. A missing import is a setup problem,
not proof of the intended behavior failure. With a callable scaffold such as
`def average(values: list[float]) -> float: raise NotImplementedError`, rerun and
verify that the test fails because the behavior is not implemented. Record what
actually happened; never invent a red result.

## Green: implement the smallest correct step

Returning `0.0` satisfies this first case. Next add a nonempty example before
extending the implementation:

```python
def test_average_of_two_values() -> None:
    assert average([2.0, 4.0]) == 3.0
```

Run it to observe failure, then implement:

```python
def average(values: list[float]) -> float:
    if not values:
        return 0.0
    return sum(values) / len(values)
```

Rerun both tests. Add further agreed boundaries in small cycles; do not infer
DevTrack business rules from this toy example. A regression fix follows the same
pattern: reproduce the observed defect with a failing test before fixing it.

## Refactor: improve structure while preserving behavior

Once green, improve names or remove duplication only when useful. For example,
rename the local parameter `values` to `numbers` for clarity without changing
the calculation, then rerun the tests. Refactoring is optional when the code is
already clear; a behavior change starts another red cycle.

Keep assertions tied to expected outputs. Do not assert that `sum` was called,
or change an expected average to match a faulty calculation. If the requirement
is ambiguous, resolve it before encoding a new expectation.
