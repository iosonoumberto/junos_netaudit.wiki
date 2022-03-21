We can identify tow types of people that will interact with this tool:
* developers
* end users

In this section I will try to define different tasks and responsibilities.

## Developers

Developers will "touch" the code
* to add new features
* to fix issues

Developers need programming skills
* python3
* PyEz
* git

Developers also need to understand how data are retrieved from devices
* PyEz tables & views
* non standard commands logic

Developers, implicitly, also inherit End users responsibilities.

## End users

End users are not supposed to know Python, even if it is a nice to have.

Main end users tasks are:
* run audit script
* run gen_rep script
* understand tool file hierarchy to locate device data, configuration files, command and checks file and so on
* write new table&view
* add new checks
* interact with developer to deal with non standard commands and define new test types

More in details...

Generic
* [[ Pre requisites and Installation ]]
* [[ End User previous knowledge ]]
* [[ Tool files structure ]]

Auditing phase:
* [[ Understanding and running the audit script ]]
* [[ How to extract data from devices ]]
* [[ Audit configuration files ]]
* [[ Audit commands file ]]
* [[ Specify devices to be audited ]]

Checks phase:
* [[ Understanding and running the post processing script ]]
* [[ Checks file ]]
* [[ Test types ]]
* [[ How to manage thresholds ]]
* [[ Adding new checks ]]