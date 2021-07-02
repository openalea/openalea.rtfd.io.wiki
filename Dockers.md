# Dockers

[Docker](https://docs.docker.com/) is a platform which help to build images which can be used to run commands in separated environments called containers.

In OpenAlea, we use those container to create a blank environment to install OpenAlea and its dependencies, and we launch this container in a Jupyter Notebook.

## Dockerfiles

The Dockerfiles are the files that contains the code to create and run the environment in the container and install dependencies in it.
They are some recurring commands like : 
- FROM : First command in the file. Determine what the base image for the Docker is.
- WORKDIR : set the directory where the program will run
- RUN : run a command.
- SHELL [".",".","."] : run a bash command. Each different word in the command must be between two double quotes and each space is replaced with a comma.

## Jupyter Notebooks
WIP

## Python 2

A Python 2 docker is currently being generated to make OpenAlea work without problems on Python 2 even with the update to Python 3.
