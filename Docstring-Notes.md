# GL01: Docstring text (summary) should start in the line immediately after the opening quotes (not in the same line, or leaving a blank line in between)

## Bad
```python
def assert_categorical_equal(
    left, right, check_dtype=True, check_category_order=True, obj="Categorical"
):
    """Test that Categoricals are equivalent.

    Parameters
    ----------
    left : Categorical
    ...
    """
    pass
```

## Good
```python
def assert_categorical_equal(
    left, right, check_dtype=True, check_category_order=True, obj="Categorical"
):
    """
    Test that Categoricals are equivalent.

    Parameters
    ----------
    left : Categorical
    ...
    """
    pass
```

Read more about summary in [Contributing Docstring - Section 2: Extended Summary](https://pandas.io/docs/development/contributing_docstring.html#section-2-extended-summary)

## Possible false positives (need verification)
```
None:None:GL01:pandas.tseries.offsets.DateOffset.normalize:Docstring text (summary) should start in the line immediately after the opening quotes (not in the same line, or leaving a blank line in between)
```
Can't find this in the codebase.

# GL02: Closing quotes should be placed in the line after the last text in the docstring (do not close the quotes in the same line as the text, or leave a blank line between the last text and the quotes)
## Bad
```python
def unstack():
    """
    Pivot a row index to columns.

    When using a MultiIndex, a level can be pivoted so each value in
    the index becomes a column. This is especially useful when a subindex
    is repeated for the main index, and data is easier to visualize as a
    pivot table.

    The index level will be automatically removed from the index when added
    as columns."""
    pass
```

## Good
```python
def unstack():
    """
    Pivot a row index to columns.

    When using a MultiIndex, a level can be pivoted so each value in
    the index becomes a column. This is especially useful when a subindex
    is repeated for the main index, and data is easier to visualize as a
    pivot table.

    The index level will be automatically removed from the index when added
    as columns.
    """
    pass
```

## Possible false positives (need verification)
```
None:None:GL02:pandas.Timestamp.weekday:Closing quotes should be placed in the line after the last text in the docstring (do not close the quotes in the same line as the text, or leave a blank line between the last text and the quotes)
```
**Notes:**
- Can't find this in the codebase
- Only these ones left

# GL08: The object does not have a docstring
Read how to write a docstring [here](https://pandas.io/docs/development/contributing_docstring.html).
## Bad
```python

```

## Good
```python

```

## Possible false positives (need verification)
-

## Notes
- A majority of these came from `pandas/pandas/tseries/offsets.py:381` since it seems like a shared docstring, so fixing it would reduce a lot of GL08 errors.