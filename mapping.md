## Setup 
After seting up and running the FHIR-Bridge a mapping can be added by following the steps explained beyond.

### 1. Create a new branch
Each change to the FHIR bridge should have a ticket created, explaining the change. Create a new feature branch with
ticket number like: `feature/123_awesome_new_feature`, where `123` stands for the issue number
```
    # optional: make a new checkout
    git clone git@github.com:ehrbase/fhir-bridge-poc.git
    # default:
    cd fhir-bridge-poc
    git checkout -b [BRANCH-NAME]
    # At the first push:
    git push -u origin [BRANCH-NAME]
    # For later pushes:
    git push
```