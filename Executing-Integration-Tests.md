### Executing build in IntelliJ:

* Click on Run > Edit Configurations > "Add New Configuration" (+)
* Include the information bellow:
  - Tasks: build
  - Script Parameters: -Penv={enviroment_name}. Ex.: -Penv=test

### Executing tests on IntelliJ:
  - Execute in api "./gradlew integrationTest"