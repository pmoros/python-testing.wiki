## Unit test
Unit testing allows us to see how a specific unit of functionality behaves, independently of the other units, we just care about the input it handles and the expected output. A unit test must be completely independent, here is when mocking comes, if for any reason we need something from another function, we can create our dummy function and specify its return to mock it.

### Using unittest
#### Libraries and header
```python
# pylint: disable=missing-module-docstring
# pylint: disable=missing-class-docstring
# pylint: disable=missing-function-docstring

from tkinter.filedialog import test
from unittest import TestCase, main
from unittest.mock import patch, Mock
```


* **Run the test cases:** `python -m unittest discover -s "tests/unit/" -p "test_*.py"`
* **Generate coverage report (coverage.xml):** `coverage run --source python_learning -m unittest discover && coverage xml -i`

