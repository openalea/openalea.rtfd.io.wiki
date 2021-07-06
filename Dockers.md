# Dockers

[Docker](https://docs.docker.com/) is a platform which help to build images which can be used to run commands in separated environments called containers.

To build a docker from a dockerfile in a path : ```docker build -t [NAME OF THE BUILD] [PATH OF DOCKERFILE]```.
Then run it (we run it with open port for easy launch with jupyter) : ```$ docker run -it -p 8888:8888 [NAME OF THE BUILD]```

In OpenAlea, we use those container to create a blank environment to install OpenAlea and its dependencies, and we launch this container in a Jupyter Notebook.
[Travis-CI](https://github.com/openalea/openalea.rtfd.io/wiki/Continuous-integration#travis-ci-) also uses dockers to do the tests in a different environment.

## Dockerfiles

The Dockerfiles are the files that contains the code to create and run the environment in the container and install dependencies in it.
They are some recurring commands like : 
- FROM : First command in the file. Determine what the base image for the Docker is.
- WORKDIR : set the directory where the program will run
- RUN : run a command.
- SHELL [".",".","."] : run a bash command. Each different word in the command must be between two double quotes and each space is replaced with a comma.

## Jupyter Notebooks [WIP]

To run a Jupyter notebook, you need to install Jupyter: 
```$ conda install -c conda-forge jupyter``` or ```$ pip install jupyter```
Then run a notebook with ```$ jupyter notebook```. You just need to paste the link in your browser.

Jupyter Notebooks are a cluster of files, that we can share to others, modify, vizualize, comment ...
They allow us to get to modify and vizualize the files inside the container created with Docker.

## Python 2

A Python 2 docker is currently being generated to make OpenAlea work without problems on Python 2 even with the update to Python 3.
