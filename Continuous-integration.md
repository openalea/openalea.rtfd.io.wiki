# Continuous Integration

In order for OpenAlea to work, we need to test the entire build each time a commit is done. To do that we use Continuous Integration (CI) tools : 

- [Travis CI](https://docs.travis-ci.com/) to simulate tests for UNIX systems.
- [Appveyor](https://www.appveyor.com/docs/) to simulate tests for MacOS and Windows systems.

Those two will do automated tests before each commit, and inform us if something is not working.

## Travis CI : 

Travis CI is done mainly in .travis.yml files, with the help of some functions created in [Openalea/Travis-ci](https://github.com/openalea/travis-ci).
You will need to create a file similar to this example (from [Openalea/Travis-ci](https://github.com/openalea/travis-ci) documentation) : 

```
os:
  - linux
  - osx

sudo: required

services:
  - docker

env:
  # Add here environment variables to control the Travis CI build

install:
  - git clone https://github.com/OpenAlea/travis-ci.git travis-ci --depth=1
  - cd travis-ci
  - source install.sh

before_script:
  - source before_script.sh

script:
  - source script.sh

after_success:
  - source after_success.sh

after_failure:
  - source after_failure.sh

before_deploy:
  - source before_deploy.sh

deploy:
  skip_cleanup: true
  provider: script
  on:
      all_branches: true
  script: bash deploy_script.sh

after_deploy:
  - source after_deploy.sh

after_script:
  - source after_script.sh
```



Travis will be useful to simulate the installation and build the tests automatically before doing a commit. One problem with TravisCI is that it won't work with Windows and MacOS build with a Python project. So we needed another tool for that, and we choose Appveyor.

## Appveyor

Appveyor is the same as Travis : CI is done mainly in appveyor.yml files, with the help of some functions created in [Openalea/appveyor-ci](https://github.com/openalea/appveyor-ci).

You will need to create a file similar to this example (from [Openalea/appveyor-ci](https://github.com/openalea/appveyor-ci) documentation), which is a branch from [StatisKit](https://github.com/StatisKit/appveyor-ci) :

```
platform:
  - x86
  - x64

environment:
  matrix:
    # Add here environement variables to control the Travis CI build

install:
  - git clone https://github.com/OpenAlea/appveyor-ci.git appveyor-ci
  - cd appveyor-ci
  - call install.bat

before_build:
  - call before_build.bat

build_script:
  - call build_script.bat

after_build:
  - call after_build.bat

deploy:
  provider: Script
  on:
    branch: master

before_deploy:
  - call before_deploy.bat

deploy_script:
  - call deploy_script.bat

after_deploy:
  - call after_deploy.bat

on_success:
  - call on_success.bat


on_failure:
  - call on_failure.bat

on_finish:
  - call on_finish.bat
``` 