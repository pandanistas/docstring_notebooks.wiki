**Why validate docstrings?**
Historically, there was no validation on how docstrings were written. Some conventions were usually followed, but as the project grew, it was more difficult to ensure that all the API documentation pages are consistent, and don't have mistakes.

For the last two years, we've been implementing all sorts of validations to make sure every class, method, function and attribute is correctly documented.

**Where can I find the list of validations?**
The list of validations can be found here in the script that validates them: https://github.com/pandas-dev/pandas/blob/master/scripts/validate_docstrings.py#L77

**Are there validations that have been resolved fully?**
Yes. Many of them have already been fixed in all the pages, and they could be added to the CI so they are not reintroduced again. The list of errors currently validated can be seen at the CI script: https://github.com/pandas-dev/pandas/blob/master/ci/code_checks.sh#L267

**What are the list of pending errors?**
You can view the list of pending errors in the [dashboard](https://github.com/pandanistas/docstring_notebooks). 

Some of them are formatting errors. Some of them makes more sense to work when fixing the content of an object (like adding the description, or objects that simply don't have any documentation).