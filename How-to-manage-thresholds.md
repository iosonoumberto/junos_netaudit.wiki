When writing a threshold check, we need to have those threshold defined somewhere.

The chosen approach was to define those thresholds, not within the test definition itself, but inside dedicated configuration files.

This way we have the flexibility to change the threshold in a single location only without the need to go over all the defined checks once again.

Thresholds are defined in two files onside configuration folder.

## global_thresholds.yml

Here we define global thresholds that are valid for any device and any role.

File is YAML formatted.

```
ncount: 1
usedperc: 30
temp: 3
mem: 60
```

## devrole_thresholds.yml

Here we define thresholds specific for a given model:role pair.

It might happen that a global threshold is not ok for any use-case.

For example, a memory threshold for a MX960 running as CGNAT might be X while the same threshold for a MX960 running as PE might need to be Y.

File is YAML formatted.

```
mem:
  mx10008_opm: 50
  mx104_opm: 3
  mx204_opm: 12
  mx480_opm: 3
  mx960_opm: 3
```

When the script is executed, for a given device, it learns its model and role. Based on them, when performing a threshold test, it will use the global threshold unless a more specific one is defined.
