The Audit tool relies on few configuration files to provide parameters needed to have the tool working properly.

All the configuration files are written in YAML format.

Please have a look at [[ End User previous knowledge ]] to be reminded YAML needed basics.

Let's see all those files.

## settings.yml

This file contains credentials to connect to devices:

```
username: 'root'
password: 'Embe1mpls'
```

## models.yml

This file contains device models along with model-specific parameters.

In this case, the only parameter is a sleep timer called "zzz"

```
mx104:
    zzz: 1
mx960:
    zzz: 1
mx480:
    zzz: 1
mx10008:
    zzz: 1
mx204:
    zzz: 2
```

## roles.yml

This file contains device roles.

Roles are specific to customer environment and, generally, describe the network function provided by the device.

For example: CGNAT, BNG, firewall and so on.

Again, we can define per-role specific parameters.

```
pe:
  zzz: 1
bng:
  zzz: 1
sh:
  zzz: 1
opm:
  zzz: 1
```