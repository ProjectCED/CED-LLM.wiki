# Pytest

Notice: If there are database errors on tests that are unrelated to database, database is initialized somewhere. Perhaps still at start of `backend_api.py`.

## Making tests

Add a .py file that starts with "test_" into tests-folder.

![image](https://github.com/user-attachments/assets/cb75770c-925e-4624-a8d3-7f6f709d93e5)


Containing:
```
import pytest
from app.<your_module> import <your_class>
```
### Useful things to know:

Naming:
- Test function starting with "test_"
- Classes used for testing starting with "Test"

Grouping up tests on high level:
1. Add mark to pytest.ini in backend directory
2. Either use:
- `pytestmark = pytest.mark.<mark_name>` for whole file (once after imports)
- `@pytest.mark.<mark_name>` for individual function (just before each function)

Scope:
- function: The fixture is created and destroyed for each test function (default).
- class: The fixture is created once per test class and destroyed after all tests in the class run.
- module: The fixture is created once per module and destroyed after all tests in the module run.
- session: The fixture is created once per test session and destroyed after all tests in the session complete.

example:
```
@pytest.fixture(scope="module")
```

This is run after every test case:
```
@pytest.fixture(autouse=True)
```

Adding classes to bunch up tests can be useful for clarity.

Example:

![image](https://github.com/user-attachments/assets/5d5fce21-a0a4-4b1a-9b21-fdcbf3579662)


## Running the test

2 ways
Windows powershell (VS code terminal):
In backend-folder:
```
$env:PYTHONPATH = (Get-Location).Path
```
then run pytest with:
```
pytest -p no:warnings
```
or with using marks. Mark names are found in `pytest.ini`
```
pytest -m <mark_name> -p no:warnings
```
and you should get something like this:
![image](https://github.com/user-attachments/assets/06ba2339-ba50-4faa-82f6-67d9a1f7637f)

## Testing with Docker database
- Go uncomment "ports:" back for neo4j in docker-compose.yml (7474 and 7687)
- Use the following to start the neo4j only `docker-compose up neo4j --build` 
- Be sure to have matching credentials between .env and docker-compose.yml for neo4j
- Now run database tests: `pytest -m database -p no:warnings`
