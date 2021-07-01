# Continuous Integration

Automated tests are done before any commit using [Travis](https://travis-ci.org/) and [Appveyor](https://www.appveyor.com/).
You can find information about those in the links below.
- [Travis CI documentation](https://docs.travis-ci.com/)
- [Appveyor](https://www.appveyor.com/docs/)

## Travis CI : 

Travis CI is done mainly in travis.yml files.
You will need to create a file similar to this example : 

```
language: cpp

os:
  - linux
  - osx

sudo: required

services:
  - docker

env:
 - CONDA_RECIPE=conda
   CONDA_VERSION=2
 - CONDA_RECIPE=conda
   CONDA_VERSION=3

install:
  - git clone https://github.com/OpenAlea/travis-ci.git
  - cd travis-ci
  - source install.sh
  - conda config --prepend channels conda-forge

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
  script: bash deploy_script.sh

after_deploy:
  - source after_deploy.sh

after_script:
  - source after_script.sh
```