# Installation

You will find here the **recommended** way to install OpenAlea.

## Installing Conda
In order to install OpenAlea, you will need Conda, a package manager. You will find information about installing it in the [Miniconda site](https://docs.conda.io/en/latest/miniconda.html). 
Miniconda is recomended as it is the minimal build for Conda. You will only install essential and no additional useless libraries.

## Installing OpenAlea

Firstly, you will need to create a [conda environment](https://conda.io/projects/conda/en/latest/user-guide/concepts/environments.html) named "openalea", then install in this environment the OpenAlea package you want : 

    conda create -n openalea -c openalea -c anaconda openalea.<*package_name*>

For example, if you want to install _MTG_, _core_ and _Caribu_ from OpenAlea : 

    conda create -n openalea -c openalea -c anaconda openalea.lpy openalea.mtg alinea.caribu boost=1.66

Then you want to activate the environment : 

    conda activate Openalea

In this environment you can install other packages and use the OpenAlea modules normally, without modifying anything but the environment.
