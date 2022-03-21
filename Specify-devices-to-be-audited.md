The tool must know which devices it has to audit.

This is possible via a YAML file called devices.yml .

This file can be found at the top level of the repository.

## devices.yml

This file is a list of devices.

Here is an example:

```
- name: MX1_TORINO
  ip: 10.49.113.80
  role: opm
  model: mx10008
- name: MX2_MILANO
  ip: 10.49.119.173
  role: opm
  model: mx204
- name: MX3_GENOVA
  ip: 10.49.119.240
  role: opm
  model: mx960
```

For each device we need to specify:
* device name
* device ip
* device model
* device role

Models and roles must be defined within configuration files. See more at [[ Audit configuration files ]]
Device role defines which set of commands will be run against the device, as described in [[ Audit commands file ]]