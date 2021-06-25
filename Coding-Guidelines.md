### Coding Guidelines 

Refers to [PEP8](https://www.python.org/dev/peps/pep-0008/) for general guidelines on Python code.

## Namespaces

For namespace in Openalea, we preconize following [PEP420](https://www.python.org/dev/peps/pep-0420). This means you won't need to add a `__init__.py` file when creating a numspace package.

However, you will still need to add the `__init__.py` in the subpackages.

## Python version

While some of the Openalea modules are still in Python 2, we are currently modifying Openalea to be working in Python 3, while there will be another branch which will contain a Python 2 compatible version.

So all code, documentation and changes must be done in Python 3.

## Continuous Integration

Automated tests are done before any commit using Travis and Appveyor.