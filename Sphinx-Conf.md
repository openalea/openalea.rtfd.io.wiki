## Sphinx theme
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

## Openalea logo

Download the OpenAlea logo and put it your ``_static`` directory and then write in your ``conf.py`` file


```
html_static_path = ['_static']
html_logo = "_static/openalea_web.svg"
```
