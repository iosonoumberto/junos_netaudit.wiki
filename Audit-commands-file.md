The audit tool will connect to many devices and will extract data from them.

As described in [[ How to extract data from devices ]] , we rely on PyEz tables & views to achieve that.

We might define 100+ tables&views. Anyhow, not all of them may be needed for any network function. For example, a command checking NAT statistics will be very useful for a CGNAT box but totally useless for a BNG one.

For this reason, within the configuration folder, we have a file called commands.yml where we define which commands the tool must run and on which devices.

## commands.yml

This file is written in YAML format and provides a list of commands that the audit tool must run against devices.

Each command is an element of the list:

```
- name: "chassis_inv"
  display_name: "show chassis hardware"
  supp_plat: ["pe", "bng", "cgn", "opm", "sh"]
  2re: all
```

Each element of the list is a command represented by a dictionary with 4 keys:
* name of the command: this name MUST MATCH the name of the corresponding table & view files. This is mandatory in order to have the tool working!
* display name: user-friendly command name (typically the CLI show command)
* supp_platf: a list of supported platforms. Here, we specify roles to understand whether a command has to be run against a machine or not. In this case, if our device is a BNG, then the tool will execute the command as "bng" is among the supported platforms for this command
* 2RE: specifies whether this command works with any device, with a single RE device or a dual RE device. Possible values are: "all" for any device, "True" for dual RE and "False" for single RE

## Commands name and table&view definition

Let's consider this command within commands.yml:

```
- name: "ospf_iface"
  display_name: "show ospf interface"
  supp_plat: ["pe", "cgn", "opm", "sh"]
  2re: all
```

Name "ospf_iface" assumes and requires that we have a file called "ospf_iface.yaml" within "tableviews" folder.

Moreover, that table defined within that file must use that same name:

```
ospf_iface:
 rpc: get-ospf-interface-information
 args:
   interface-name: "[ge|xe]*"
 item: ospf-interface
 key: interface-name
 view: OspfIfaceView

OspfIfaceView:
 fields:
  iface: interface-name
  ncount: neighbor-count
```

Summing up, we need the name to match in three different locations:
* "name" in command definition within configuration/commands.yml
* a file with extension ".yaml" in tableviews folder
* table name inside the file defining the table & view

## Integrating new commands

To integrate new commands is easy and does not require to touch/change the Python code.

The following procedure must be followed:
1. define the table & view (assume table name is XXX)
2. save the file as XXX.yaml in tableviews folder
3. add a new list element within configuration/commands.yml
4. inside the new element, key "name" MUST be XXX