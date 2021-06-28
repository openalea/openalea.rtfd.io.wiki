# Coding Guidelines 

Refers to [PEP8](https://www.python.org/dev/peps/pep-0008/) for general guidelines on Python code.

## Python version

While some of the Openalea modules are still in Python 2, we are currently modifying Openalea to be working in Python 3, while there will be another branch which will contain a Python 2 compatible version.

So all code, documentation and changes must be done in Python 3.

## Namespaces

In Python, Namespaces packages (nspkg) are quite useful to easily import packages via ```pip install``` , ```python install```, or ```conda install```.
They are divided in 3 types : 
- [pkg_ressources](https://setuptools.readthedocs.io/en/latest/pkg_resources.html#)
- [pkgutil](https://docs.python.org/3/library/pkgutil.html)
- Native namespaces packages (aka [PEP420](https://www.python.org/dev/peps/pep-0420))

The main difference is that a ```__init__.py``` file can be absent from Native namespaces, while mandatory for the others.
The path of a Native namespace namespace will be like : 
```
setup.py
openalea/
    core/
        __init__.py
        file.py
   vpltk/
```
While other will be like : 
```
setup.py
openalea/
    __init__.py
    core/
        __init__.py
        file.py
   vpltk/
```
Also, pkg_ressources and pkgutil namespaces are compatible with Python 2, and pkg_ressources is dependant on SetupTools to work.

Currently, Openalea uses pkg_ressources nspkg. They were used back in Python 2, and now they can cause compatibility problems when different modules from the same nspkg are installed using different commands.

So we decided to use [PEP420](https://www.python.org/dev/peps/pep-0420) namespaces from now on, since we will be working only on Python 3, and so all namespaces packages must follow this format.
You can then omit or not the ```__init.py__``` as you wish, however, you will still need to add the `__init__.py` in the subpackages.