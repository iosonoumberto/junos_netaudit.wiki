Checks to be performed are specified within a file located at configuration/checks.yml.

This file is a YAML formatted file whose content is a list of checks that have to e run.

Each check is defined through few keys:
* desc: check description
* cmd: command to run the test on (this will identify the level 1 key inside the device json file. Please refer to [[ this | Understanding-and-running-the-audit-script#json-file-structure ]] page
* test: type of check. Please refer to [[ Test types ]]
* tfield: field on which we want to perform the test. This is a level 3 key in the device JSON file. This field was specified when defininf the table&view. Please refer to [[ How to extract data from devices ]]
* test type specific parameters

If the checks file is not well written, any inconsistency will be caught during the validation phase.