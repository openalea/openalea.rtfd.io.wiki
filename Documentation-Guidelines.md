# Documentation
To get to explain how code works, we need to get some documentation in our code, and in this document, you have some of the rules we created for Openalea.

## Docstrings

Openalea uses autodoc from Sphinx to compile automatically the documentation from docstrings, given that they are correctly formatted.

### Docstring style chart

- You can see an example of documentation [here](wiki/Documentation-Examples)
- Docstrings must be surrounded by triple quotes

- Parameters must follow the following schema :
```
Parameters
----------
Var1 : type
    Description of `Var1`
Var2
    Description of `Var2` (type not specified)
``` 

- Returns are pretty similar : 
```
Returns
-------
Var3 : int
    Description `Var3`
```

- Errors can be detailed in a special field : 
```
Raises
------
ErrorRaised
    Brief explanation of the error.
```

We use the NumPy docstring style, with more information [here](https://numpydoc.readthedocs.io/en/latest/format.html#style-guide)
## API documentation