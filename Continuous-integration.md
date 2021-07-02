# Continuous Integration

In order for OpenAlea to work, we need to test the entire build each time a commit is done. To do that we use Continuous Integration (CI) tools : 

- [Travis CI](https://docs.travis-ci.com/)
- [Appveyor](https://www.appveyor.com/docs/)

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

WIP
