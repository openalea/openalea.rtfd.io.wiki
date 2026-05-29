# Configuration

## State of the art

## Python configuration

https://www.testmuai.com/blog/python-configuration-file/

A python configuration is a file where we can modify how the program work without changing the code. We put the arguments in the command line. We can import JSON file, the JSON file is a configuration file. The JSON file have a structure in key-value pairs. 
Python configuration files can be in different formats as INI and YAML too. 
Choosing the file format for the python configurations files is essential, we choose this in function of various factors, as effectiveness. In the configuration file, comments are essential for understand the configuration settings. Configuration can be util for test automation, for example, the settings of a web application test: the URL of the web application, user's username, password.

The first step is creating a directory for storing Python configuration files for a better organization. The next step is initializing the Python configuration files, creating a file using the right format and completing with the configuration settings. For the INI files, we can utilize the ConfigParser module, we import the class ConfigParser then we use the read() method to load the INI file. And we can access to the configuration values using the get() method specifying the section and the corresponding key. For JSON files, we can import json and with open(), we open the json file and then load the contents of the file using the load() function from the json module.

### Choosing the right configuration file format

https://www.testmuai.com/blog/python-configuration-file/

We can choose the right file in function of their advantages and shortcomings. 
The INI files have a easy-to-understand format and are compatible with multiple programming languages and the key-value pairs are organized into sections. And their shotcomings is they can't support complex data structures. The YAMAL files are also a easy-to-understand format but they aren't compatible with multiple programming languages. The advantages of JSON is the simplicity and compability. The syntax is similar to JavaScript objects but JSON have a strict syntax and a lack of comments. When we choose the right file, we have several factors as readability, flexibility and integration with tools and librairies.

### Key-value pairs

https://www.testmuai.com/blog/python-configuration-file/

The key designate a configuration parameter, the value is the setting of this parameter. The sections regroup different functionalities of the parameters. 

### Toml configuration file

https://fr.wikipedia.org/wiki/TOML
https://openalea.readthedocs.io/en/latest/development/guidelines.html

Toml is also based on key-value format. The format of Toml use sections, key-value pairs and comment. In most cases, we can use setuptools, is a build system. With the build system, the python project became a package and the setuptools can read the configuration in the toml file. [build -system] mention which system build we are going to use, "requires" we put the system build.

### IPython configuration

https://ipython.readthedocs.io/en/stable/config/intro.html
https://ipython.readthedocs.io/en/2.x/development/config.html?highlight=python

A configuration object is a simple dictionary like class, theses classes are dotted attribute style access, for example "cfg.Foo.bar". A IPython singleton is any object which there is a single canonical instance. A SingletonConfigurable is a configurable class with a special method "instance()".  We can run Application without passing objects around everywhere. For instance, to get the current running Application instance, simply doing : "app = Application.instance()". The config change the values of a class. A configuration object is similar to a dictionary with more features as access by values. The config file is a Python script.
For create configuration file, we need to put on the terminal "ipython profile create [username]". When we create a profile, the file  will be named ipython_config.py. The file contains an object c. This file modify an object. IPython can execute code, JSON can't.
IPython can also use JSON file too, we can create the JSON file with ipython_config.json, and we put an object JSON equivalent to the ipython_config.py. In the python file, we modify an object and in JSON, the same but with a dictionary. We can use JSON file when we need to define a dictionary but JSON can't execute code. So we have to see what is the better option, if we need or not to execute code. 
In IPython, all the configurable value can be set on the command line with this syntax ipython --ClassName.attribute=value, we choose the class we need to configurate, the attribute and the value we want to put. The command line do the same thing as the config file. Also the command line always override options set in a configuration file. We also can modify the config with the command %config but the changes wouldn't be saved, this only affect the current session, it's useful for testing.
We can also run a IPython file with python, creating a configuration object, for example "c = Config()". And we start ipython with our configuration IPython.start_ipython(config=c) importing IPython. 

A IPython profile is a directory, we create the profile with "ipython profile create foo". This directory contains configuration file, logs. The idea is that users often want to maintain a set of configuration files for different purposes, different environment IPython, for example a profile for NumPy or SymPy. The profile has their own configuration, this util for a better organization too.
A Systemwide configuration is a configuration shared by everyone.


### Jupyter configuration

https://perso.univ-lyon1.fr/marc.buffat/COURS/BOOK_VALIDATION_HTML/config_jupyter.html


### Bibliography

https://www.testmuai.com/blog/python-configuration-file/
https://ipython.readthedocs.io/en/2.x/development/config.html?highlight=python
https://fr.wikipedia.org/wiki/TOML
https://openalea.readthedocs.io/en/latest/development/guidelines.html
https://ipython.readthedocs.io/en/stable/config/intro.html
https://perso.univ-lyon1.fr/marc.buffat/COURS/BOOK_VALIDATION_HTML/config_jupyter.html


# OpenAlea

All OpenAlea project should be used with different package as package for build documentation, other one for package documentation and package source code and package tests. Also a README.md file with the name of project, the status of the project and installation instructions. OpenAlea use CI/CD, that are a system that allow to automate the building and testing. All the package can be tested automatically. The only thing that we need to do is adding a file in the project, and doing a push, a pull and create a tag. 
In the OpenAlea, the documentation is written with Sphinx and ReadTheDocs build the documentation using the environment 

## Package Resources

We can include data files that is not a python file, this can be a JSON file, DDL. The resource is mandatory for your python source code to run. We can create specific directory, if the resource is so large, we can distribute as an external resource. The resource is only used in tests, we can add a test/data dir. 
We also can access to file by using relative paths when the code will be cloned Git. We generally use this method in test file. Distributing as a package resource means include file who are not python file and be available. We can access on the file in a python code with importlib.resources.

## Building the package

We can build a conda package, OpenAlea use conda.


# Hydroroot

## Parameters class

The parameters in the python class **parameters**. The parameters are passed to the class by reading a yaml file, for example we have the file parameter.yml, the file serves to configurate a HydroRoot simulation. HydroRoot read an architecture file. If read_architecture is True, they generate automatically but if read_architecture is False, the parameters would generate the architecture. HydroRoot can be tested with many values for the same one parameter with a list of values.
In the first step, we would read the yaml file and set the parameters variables, Parameters() create an object with all the parameters and read_file would read the yaml file. And we can access to the parameters  with parameter. as parameter.archi['primary_length']. We read the architecture file and build the MTG, the function root_builder build the MTG.


## Dataclasses 

We need first to import dataclass from dataclasses. The decorator @dataclass add automatically the special methods as ___init___, __repr___, __eq___ and more. field() configurate a parameter, this can be default.


## init_parameter.py

https://pyyaml.org/wiki/PyYAMLDocumentation
https://docs.python.org/3/library/glob.html

We have 4 import: numpy, yaml, pandas and glob. When we create the object parameters and we also read the yml file, the new parameters values would be these in the yml file. The Parameters class has 5 sections: archi, hydro, solute, exp and output. Each section would have new parameters from the yml file. These 5 sections are dictionaries. Parameters class first create 5 dictionaries with default parameters and the new parameters would be replaced from the yml file parameters. 
Why we use dictionaries ? Because each section has their own fields, each section has key-value. The parameters are in the format key-value. The key is the parameter name, for example, in hydro they keys would be : k0, axial_conductance_data. And it's more organized and easy to read. 

The __init__ function is a constructor, self is the object that I'm going to create. The function create 5 dictionaries with default values. Why we put first default values ? So we can use the object Parameters and to avoid errors as missing parameter.

The read_file function has 2 parameters: self and filename is None by default. The method read the yml file that I put in the argument and set the class variables. The function first open the file and read as a dictionary because the yml file has a key-value format. The function yaml.load() convert the yml file into a python dictionary. We have 5 for loops, parameter is the dictionary that we obtained, archi, hydro, solute, exp and output are the keys from this dictionary. These are dictionaries, so we modify the values from the keys in archi with the new parameter from the yml file. The next step in the read_file function is that we transforme the parameters in list only if needed because HydroRoot can do many simulations, if the value is a list, this modify nothing. Why we don't close the file ? We should close the file. And after we initialize the calculation.

The  init_calculation function is going to open the 2 files from archi['length_file'] and store the datas in archi['length_data']. The files from archi['lenght_file'] contains 2 columns: LR_length_mm  and relative_distance_to_tip. The loop browse each file from archi['length_file'], glob() finds pathnames using pattern, in this case the pattern f, d_path is the file path. We read the file with pandas, pd is a date with 2 columns and we sort the lines from pd and we add pd to self.archi['length_data']. After, we are going to see if set the seed to None if seed is not an integer nor a list of integer. If see is a String, d_path is the file path and we would remplace seed by a empty list and with linelist we would read all lines of the file and doing a list. And also convert the line to integer, if the line is an integer, we add the value, if not, we break.
If seed is not an integer and a list, seed would be None.

The parameters_to_list function transform parameter to a list. The first step is verify if the parameter is not a list. The first case is the parameter is a string and start with range, we would replace range and convert to a list. In the other case, if the parameter is a float or a int, we convert this to a list with only 1 element.

In conclusion, parameters convert yml in parameters. This code is specific to HydroRoot, the parameters are only usable by HydroRoot.

# Hydroshoot 

The JSON file is the configuration file with sections: simulation, planting, phenology, mtg_api, numerical_resolution, irradiance, energy, hydraulic, exchange, planting and soil.
The params.json file is one of the most important file for the configuration.


## io.py

In model.py, we call inputs = io.HydroShootInputs(path_project=wd, path_weather=path_weather, user_params=params, scene=scene, write_result=write_result, path_output_file=path_output, **kwargs). Inputs take the parameters to build an object HydroShootInputs and inputs.params are the final parameters of the model. 

The init function store the values ​​received as parameters. If the user share a parameter with the name of 'form_factors'. Then we create an object Params who read the JSON file.

The HydroShootInputs class read the parameters with Params class. The params.json is read in the __init__ function. With self.params, we store the result in the params field. Params would read the json.file.
The function __init__ in the HydroShootInputs class receives in the parameters: the directory of the project, the weather file and others. And we store these parameters, the **kwargs parameter store all the others arguments and put them in a dictionary.
The params in __init__ would create a Params object (with all the sections in objects) and this object contains all the parameters from the model.
The function verify_inputs() recover the object Params and check if params.irradiance.E_type the unit is valid. The files have to be coherent with the configuration params.json.


## params.py

https://www.geeksforgeeks.org/python/json-load-in-python/

Params is a class receives 2 arguments: the path of the json file and a python dictionary. If user_params is None, we read the JSON file. If not, we use the dictionary, user_params contains all the sections of the params.json file, in a dictionary format. And the __init__ function would create object of the different section. The _get_user_params function would read the params.json file and convert this to a python dictionary with the function load() and return the dictionary.
The _validate_user_params function would check if the dictionary respect the params_schema.json format, the params_schema.json contains how should be the format: the sections, the values, the keys and the types.
The configuration is the params.json file, and params.py would read this file and convert each section in a python object.


# Configuration

The sections from HydroRoot are: archi, hydro, solute, exp and output.
The sections from HydroShoot are: simulation, planting, phenology, mtg_api, numerical_resolution, irradiance, energy, hydraulic, exchange, planting and soil.

HydroRoot and HydroShoot, both use hydraulic paramater. HydroRoot use in the exp section psi_e and HydroShoot use psi_min and psi_soil. We need to create a configuration class for HydroRoot and HydroShoot. I would first create a JSON file with HydroRoot and HydroShoot, with all the parameters and sections they contains. We can do a unique hydraulic section.

A configuration class that can read a JSON file and choosing many sections with a tree of sections, each section would be a dictionary.
