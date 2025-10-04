# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is an MkDocs documentation project for a Python `calculator` module that demonstrates documentation best practices using the Diátaxis framework. The project serves as a reference implementation for creating structured project documentation with Python, MkDocs, mkdocstrings, and the Material for MkDocs theme.

## Architecture

### Documentation Structure
The documentation follows the Diátaxis framework with four distinct sections:
- **Tutorials**: Learning-oriented content for newcomers
- **How-To Guides**: Problem-oriented solutions for specific tasks  
- **Reference**: Information-oriented technical implementation details
- **Explanation**: Understanding-oriented background and context

### Code Structure
- `calculator/`: Python package with mathematical calculation functions
  - `__init__.py`: Package initialization with module documentation
  - `calculations.py`: Core mathematical operations (add, subtract, multiply, divide)
- `docs/`: Documentation source files in Markdown
- `mkdocs.yml`: MkDocs configuration with Material theme and mkdocstrings plugin
- `site/`: Generated documentation output (built by MkDocs)

### Key Technologies
- **MkDocs**: Static site generator for documentation
- **mkdocstrings**: Automatic API documentation from Python docstrings
- **Material for MkDocs**: Modern documentation theme
- **Python docstrings**: Google-style docstring format with examples

## Development Commands

### Environment Setup
```bash
# Activate virtual environment
source .venv/bin/activate
```

### Documentation Development
```bash
# Serve documentation with live reload during development
mkdocs serve

# Build static documentation site
mkdocs build

# Show required dependencies for current mkdocs.yml
mkdocs get-deps

# Deploy to GitHub Pages
mkdocs gh-deploy
```

### Testing and Validation
```bash
# Run doctests in the calculator module
python -m doctest calculator/calculations.py -v

# Test calculator module interactively
python -c "from calculator import calculations; print(calculations.add(2, 4))"

# Import and inspect module
python -c "import calculator.calculations; help(calculator.calculations)"
```

## Development Workflow

1. **Documentation Changes**: Edit Markdown files in `docs/` directory
2. **Code Changes**: Modify Python files in `calculator/` package
3. **Live Preview**: Use `mkdocs serve` for real-time preview of documentation changes
4. **API Documentation**: mkdocstrings automatically generates reference documentation from Python docstrings
5. **Testing**: Run doctests to validate code examples in docstrings
6. **Build**: Use `mkdocs build` to generate production-ready site

## Important Notes

- The project uses a virtual environment (`.venv/`) with Python 3.12.7
- Docstrings include executable examples that are validated via doctest
- The `site/` directory contains generated output and should not be manually edited
- API reference documentation is automatically generated using the `:::` syntax in reference.md
- All mathematical functions return float values for consistency

## Auto-generated Documentation

The `docs/reference.md` file uses mkdocstrings syntax (`:::`) to automatically generate API documentation from the calculator module's docstrings. Any changes to function signatures or docstrings in the Python code will automatically reflect in the generated documentation.