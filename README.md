# Test-Driven Development (TDD) Calculator Example

## What is TDD?
Test-Driven Development (TDD) is a software development approach where you write tests *before* you write the actual code. Think of it like writing a grading rubric before taking a test. It helps ensure your code does exactly what it's supposed to do from the very beginning.

The core of TDD is the **"Red-Green-Refactor"** cycle:
1. **Red (Write a test):** Write a simple test for a new feature. This test will initially fail (show up as "red") because the feature hasn't been built yet.
2. **Green (Write code):** Write just enough code to make that test pass ("green"). It doesn't have to be perfect; it just has to work.
3. **Refactor (Clean up):** Clean up and improve the code you just wrote, while ensuring the tests still pass.

## What's in this Project?
This project is a simple calculator built using the TDD approach in Python.
It includes two main files:
- `calculator.py`: This contains the actual code for adding, subtracting, multiplying, and dividing numbers.
- `test_calculator.py`: This contains the tests that verify the calculator works correctly.

## Step-by-Step: What We Did

### Step 1: Setting Up the Tests (The "Red" Phase)
Before writing any calculator functions, we started with `test_calculator.py`. We used a testing framework called **pytest**, which is a popular tool for running Python tests.
We wrote tests for each mathematical operation. For example, for addition:
```python
def test_add():
    assert add(2, 3) == 5
```
An `assert` statement simply states a fact we expect to be true. If `add(2, 3)` doesn't equal `5`, the test will fail and alert us.

We also tested "edge cases," like what happens when we try to divide by zero:
```python
def test_divide_by_zero():
    with pytest.raises(ValueError, match="Cannot divide by zero."):
        divide(5, 0)
```
This test makes sure our calculator purposefully raises a specific error (`ValueError`) instead of just crashing unexpectedly.

### Step 2: Writing the Code (The "Green" Phase)
Once we had tests that failed (because the functions `add`, `subtract`, etc., didn't actually exist yet), we moved to `calculator.py`.
We wrote small, simple functions to satisfy each failing test.
```python
def add(a, b):
    """Returns the sum of a and b."""
    return a + b
```
We did this for subtraction, multiplication, and division. For division, we added logic to raise a `ValueError` if the second number is zero, matching the test we wrote earlier.

### Step 3: Running Tests and Checking Coverage
We ran the tests using `pytest`, and all tests passed! This confirmed our simple calculator functions worked exactly as expected.

We also generated a **Code Coverage** report. Code coverage measures how much of our actual code (`calculator.py`) is executed when our tests run. 
We used a tool called `pytest-cov`, which showed us a percentage (we achieved 100%!) indicating that every single line of our production code was tested. The `htmlcov/index.html` file contains a visual representation of this report that you can open in a web browser.

## Key Concepts for Beginners

- **Unit Testing:** Testing small, individual pieces of code (like a single function) in isolation to ensure they work correctly. That's what `test_calculator.py` is doing.
- **pytest:** A specific tool that searches for tests in your files (functions starting with `test_`) and runs them for you, reporting which ones passed and failed safely.
- **Code Coverage:** A helpful metric that tells you what percentage of your source code is executed while running the tests. High coverage gives you confidence that your code has been thoroughly tested.
- **Edge Cases:** Unusual or extreme situations that might cause bugs (like dividing by zero, or adding negative numbers together). We explicitly wrote tests for these to ensure our code handles them gracefully and consistently.

By following TDD, we were able to build a surprisingly sturdy calculator where we can be confident each operation works perfectly, even in tricky edge cases!
