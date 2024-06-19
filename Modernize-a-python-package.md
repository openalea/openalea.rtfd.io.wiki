Inspired from [this article](https://packaging.python.org/en/latest/guides/modernize-setup-py-project/#how-to-modernize-a-setup-py-based-project) and [this tool](https://learn.scientific-python.org/development/guides/repo-review/).

## 1. Project Structure

### Recommended Structure


```
project/
├── .github/
│ └── workflows/
├── doc/
├── src/
│ └── project/
│ ├── init.py
│ └── main.py
├── test/
│ └── test_main.py
├── .gitignore
├── LICENSE
├── README.md
├── pyproject.toml
```

## 2. Configuration with [`pyproject.toml`](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/)

### Basic Configuration
```toml
[build-system]
requires = ["setuptools", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "your_project"
version = "0.1.0"
description = "A brief description of your project"
readme = "README.md"
authors = [{ name = "Your Name", email = "your.email@example.com" }]
license = { text = "CeCILL" }
keywords = ["example", "project"]
requires-python = ">=3.8"
dependencies = []

[tool.setuptools.packages.find]
where = ["src"]
namespaces = true
```

**TODO** : Link to the namespace wiki page
## 3. Documentation

### Writing Documentation

Ensure comprehensive and accessible documentation. Use [Sphinx](https://www.sphinx-doc.org/en/master/) and host on [ReadTheDocs](https://readthedocs.org/dashboard/).

**TODO** : link (or update) to the doc page for OpenAlea (configuration, logo, configuration file for rtfd with conda, ...). Add examples.

## 4. Testing

### Writing Tests
Use `pytest` to write and run tests. Place test files in the `test/` directory.

**TODO** : Link to a specific wiki page about simple to complex test examples

## 5. Continuous Integration

Set up [Continous Integration](https://github.com/openalea/openalea.rtfd.io/wiki/Continuous-integration)

## 6. Checklist

To ensure quality of your package, please use this checklist:

- [ ] **Project Structure**: Organize code, documentation, and tests.
- [ ] **Configuration**: Use `pyproject.toml` for build and project metadata.
- [ ] **Dependencies**: Clearly define necessary and optional dependencies.
- [ ] **Documentation**: Write and maintain comprehensive documentation.
- [ ] **Testing**: Implement tests using `pytest`.
- [ ] **Continuous Integration**: Set up CI pipelines (e.g., GitHub Actions).

