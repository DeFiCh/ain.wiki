# Guide on functional tests

Functional tests or integration tests aim to reproduce users interaction in a clean network (regtest). 
Developers writing functional tests must use the [DefiTestFramework](https://github.com/DeFiCh/ain/blob/68d44fbcc06a04b099cd92a4563a59ec1316c0c7/test/functional/test_framework/test_framework.py#L56).
This framework contains helper functions and utilities to interact with `defid` and `defi-cli`.

All tests using DefiTestFramework must implement the function `def run_test(self)`. This will be the starting execution point of the tests after all nodes in regtest network have been deployed.

## Best practices

### 1. Test setup
Data used in the test should be created in isolation to the execution of the test. Using separate functions for initialising the chain is encouraged. 
A good practice would be to use a setup function as in [this example](https://github.com/DeFiCh/ain/blob/b2ba9a266fe64d5fc33584097096016004e4817c/test/functional/feature_loan_vault.py#L262-L268)

### 2. Test Scenarios
Define the test scenarios following this:
- The purpose of the scenarios is to **cover basic functionality** and **edge cases**.
- A scenario must be **independent** from others.
- Each scenario is **represented by a function** in the test class. This function's name should be as descriptive as possible.
  ```python
  def test1(self): # does not say anythong about the scenario and it's scope
  def create_vault_take_minimum_loan(self): # give's us a better understanding of what this scenario will cover
  ```  
  - If the scenario is more complex expand the description with a comment above the function. Try to make it easy for someone else to understand what you are trying to test.
- Create a **[task list](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/about-task-lists) in the Github PR** with all the scenarios (implemented or not).

### 3. Test Rollback:
Use the `@DefiTestFramework.rollback` whenever possible. Basic usage is achieved by adding `@DefiTestFramework.rollback` to the top of any test function definition.
```python
@DefiTestFramework.rollback
def test1(self):
    # test scenario
``` 
A more detailed description with examples on how to use this decorator can be found here: [#1713](https://github.com/DeFiCh/ain/pull/1713)


