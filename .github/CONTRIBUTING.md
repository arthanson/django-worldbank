# Contributing to django-worldbank

Thank you for your interest in contributing to django-worldbank!

## Development Setup

1. Clone the repository:
```bash
git clone https://github.com/yourusername/django-worldbank.git
cd django-worldbank
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install development dependencies:
```bash
pip install -e ".[dev,test]"
```

4. Set up the database:
```bash
createdb worldbank_dev
```

## Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=worldbank

# Run specific test file
pytest tests/test_models.py
```

## Code Style

We use `ruff` for linting:

```bash
# Check code
ruff check worldbank/

# Auto-fix issues
ruff check --fix worldbank/
```

## Making Changes

1. Create a branch for your changes:
```bash
git checkout -b feature/your-feature-name
```

2. Make your changes and add tests

3. Run the test suite:
```bash
pytest
```

4. Commit your changes:
```bash
git commit -m "Add feature: description"
```

5. Push and create a pull request

## Adding New Indicators

To add new indicators to a category:

1. Edit `worldbank/conf.py`
2. Add indicator codes to `INDICATOR_CATEGORIES` dict
3. Optionally add to `CATEGORY_INDICATORS` for category imports

## Pull Request Guidelines

- Include tests for new functionality
- Update documentation as needed
- Follow existing code style
- Keep commits focused and atomic
- Write clear commit messages

## Reporting Issues

- Check existing issues before creating a new one
- Include Python, Django, and package versions
- Provide steps to reproduce the issue
- Include error messages and tracebacks

## Questions?

Feel free to open an issue for questions or discussion.
