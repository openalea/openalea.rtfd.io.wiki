# Documentation
To get to explain how code works, we need to get some documentation in our code, and in this document, you have some of the rules we created for Openalea.

## Summary
- [Sphinx theme](https://github.com/openalea/openalea.rtfd.io/wiki/Documentation-Guidelines#sphinx-theme)
- [Docstrings](https://github.com/openalea/openalea.rtfd.io/wiki/Documentation-Guidelines#Docstrings)
- [README file](https://github.com/openalea/openalea.rtfd.io/wiki/Documentation-Guidelines#writing-the-readme-file)
- [API documentation](https://github.com/openalea/openalea.rtfd.io/wiki/Documentation-Guidelines#api-documentation)

## Sphinx theme --- [Go to start](https://github.com/openalea/openalea.rtfd.io/wiki/Documentation-Guidelines#summary)
To stay in the same style as us, you need to work with the [Read the Docs Sphinx Theme](https://docs.conda.io/en/latest/miniconda.html).
The theme can be installed like this : 

`pip install sphinx_rtd_theme`

Once you’ve installed the theme, write in your conf.py file :

`
html_theme = "sphinx_rtd_theme"
`

Then write in the same file : 

`
html_theme_options = {
         'logo_only': True
}
`

### Openalea logo

Download the OpenAlea logo and put it your ``_static`` directory and then write in your ``conf.py`` file


```
html_static_path = ['_static']
html_logo = "_static/openalea_web.svg"
```

## Docstrings --- [Go to start](https://github.com/openalea/openalea.rtfd.io/wiki/Documentation-Guidelines#summary)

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

### Docstring example
Here is an example of a documented function

```
def Function(x: int, y: float, z: str = None) -> int:
    """
    Main purpose of the function.

    Parameters
    ----------
    x : integer
        Any information about `x`
    y : float
        Additional info about `y`
    z : String
        Additional info about  `z`

    Additional information can fit here. 

    Returns
    -------
    int
        details about the return value

    Raises
    ------
    ValueError
        if `x == 0`
    """
    pass
```

## Writing the README file --- [Go to start](https://github.com/openalea/openalea.rtfd.io/wiki/Documentation-Guidelines#summary)

README files are generally using Markdown in our packages, and need to contain information among those : 

- Documentation : Link to the official documentation of the package
- Configuration : What do you need to install this package
- Installation : how to install the module from a shell
- Usage : Short tutorial on how to use the module for a non-specialized audience
- Contribution : link to [Git workflow](http://virtualplants.github.io/contribute/devel/git-workflow.html)
- File manifest : list of files
- Copyright and licensing
- Bugs
- Credits


## API documentation --- [Go to start](https://github.com/openalea/openalea.rtfd.io/wiki/Documentation-Guidelines#summary)