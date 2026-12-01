# Automated Software Testing

A collection of Python examples and automated tests using **pytest**. This repository demonstrates different software testing techniques through practical exercises.

## Topics Covered

| Folder | Topics |
|---|---|
| `Assertions_Testing` | Assertions, collections, floating-point comparisons, skips and xfail |
| `Bank_Testing` | Unit testing, independent and dependent tests |
| `Positive&Negative_Testing` | Positive and negative input validation |
| `Roman_Testing` | Roman numeral validation and conversion |
| `Fixture_Testing` | Fixtures, scopes, setup and teardown |
| `Mock_Testing` | Mock objects, patching, exceptions and side effects |
| `param-lab` | Parametrized, data-driven and CSV-based testing |
| `coverage-lab` | Measuring test coverage |

## Requirements

- Python 3.10 or newer
- pytest
- coverage

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## Running Tests

Run the complete test suite from the project root:

```bash
python -m pytest -q
```

Run tests from an individual folder:

```bash
python -m pytest -q Fixture_Testing
```

## Code Coverage

Go to the coverage exercise folder:

```bash
cd coverage-lab
```

Run tests with coverage:

```bash
python -m coverage run -m pytest
```

Display the coverage report:

```bash
python -m coverage report -m
```

## Project Structure

Each folder contains exercises focused on a particular testing concept. Test files use the `test_` naming convention and are collected by pytest.

This repository is intended for learning and practicing automated software testing with Python.