# Modernizing from `setup.py` to `pyproject.toml`

## Introduction

Transitioning from `setup.py` to `pyproject.toml` simplifies and modernizes Python package management. This guide helps you make the switch and addresses related questions.

## Pros and Cons of Switching from `setup.py` to `pyproject.toml`

### Pros
1. **Standardization**: `pyproject.toml` follows PEP 518, promoting a standardized project configuration.
2. **Simplified Configuration**: Consolidates build system requirements and project metadata in a single file.
3. **Tool Compatibility**: Enhanced support for modern Python tools like Poetry and Flit.
4. **Future-Proof**: Aligns with the future direction of Python packaging.

### Cons
1. **Learning Curve**: Requires learning the TOML format and new configuration syntax.
2. **Limited Features**: Some advanced build steps may still require `setup.py`.
3. **Tooling Maturity**: Some tools may not fully support `pyproject.toml` yet.
4. **Backward Compatibility**: Older environments and tools may not recognize `pyproject.toml`.

### Conclusion
Switching to `pyproject.toml` offers many advantages, but consider your project's specific needs and the current ecosystem support before making the change.


### Example Conversion
(Ajouter un exemple de conversion d'un projet OpenAlea)

## Need for `setup.py`

In most cases, `setup.py` is no longer needed when using `pyproject.toml`. However, it may still be necessary for:
- Complex build steps not yet supported by PEP 517.
- Backward compatibility with older tools or environments.

### Sticking with `setuptools`

`setuptools` remains a reliable and widely-supported option. It integrates well with `pyproject.toml` and handles most use cases efficiently.


**Why OpenAlea should keep `setuptools`:**
- **Language Interoperability**: OpenAlea includes many languages as C/C++, Fortran... `setuptools` supports building and distributing extensions written in C, C++, and Fortran, ensuring seamless integration.
- **Community and Support**: `setuptools` is mature and widely used, providing extensive documentation and community support.
- **Custom Build Steps**: Allows for custom build steps via `setup.py` when necessary, providing flexibility.

### Exploring Alternatives

- **Poetry**: Excellent dependency management and packaging.
- **Flit**: Simplifies publishing of pure Python packages.
- **Hatch**: Advanced features for managing and packaging projects.
