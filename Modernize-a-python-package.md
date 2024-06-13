Inspired from [this article](https://packaging.python.org/en/latest/guides/modernize-setup-py-project/#how-to-modernize-a-setup-py-based-project) and [this tool](https://learn.scientific-python.org/development/guides/repo-review/).

## 1. Project Structure

### Recommended Structure

project/
├── .github/
│ └── workflows/
├── docs/
├── src/
│ └── project/
│ ├── init.py
│ └── main.py
├── tests/
│ └── test_main.py
├── .gitignore
├── LICENSE
├── README.md
├── pyproject.toml