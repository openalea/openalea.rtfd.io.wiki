# Continuous Integration

Automated tests are done before any commit using [Travis](https://travis-ci.org/) and [Appveyor](https://www.appveyor.com/).
You can find information about those in the links below.
- [Travis CI documentation](https://docs.travis-ci.com/)
- [Appveyor](https://www.appveyor.com/docs/)

## Travis CI : 

Travis CI is done mainly in travis.yml files, with the help of some functions created in [Openalea/Travis-ci](https://github.com/openalea/travis-ci)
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