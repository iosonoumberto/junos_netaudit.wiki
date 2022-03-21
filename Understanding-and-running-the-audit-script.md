The audit script will connect to multiple devices and extract the needed data.

Finally, it will print all the collected information in a JSON output file.

## Script workflow

Let's go through a high level workflow of the script:

```
parse command line argument(s)
load configuration files
create output folder
load devices file
load command file
for each device:
    compute device specific parameters
    connect to device
    store generic device info
    for each command:
        if device supports that command:
            run command and collect data
    print collected data into a json file
```

## Command line arguments

It is possible to specify command line arguments when running the script.

Here are the currently available command line argument:
* -r: specify a role. For example, with "-r pe" only PE devices will be audited. If omitted, all the devices will be audited.

## Running the script

To run the script simply type:

```
python3 audit.py [-r <role>]
```

## Output file

Every time we run the audit script, it will create a folder where it will store all the collected data for the audited devices.

Let's assume I have a network with 3 devices.

After running the script, I have a folder with 3 json files:

```
[root@localhost junos_netaudit]# ls opm_Fri_Mar_11_07_01_26_2022/
MX1_TORINO_Fri_Mar_11_07_01_48_2022.json  MX2_MILANO_Fri_Mar_11_07_02_27_2022.json  MX3_GENOVA_Fri_Mar_11_07_02_49_2022.json
```

Folder name is the concatenation of role (or 'all' if not specified) and the time the script was run.

Similarly, each file name is the concatenation of device name and the time the script started working on that device.

This allows to run the script multiple times on the same devices without the risk to overwrite previous files.

JSON is another format that is very programming friendly.

Like YAML, its syntax easily maps to python lists and dictionaries.

This is why we decided to use JSON as output format as the output of the audit script will be the input of the post-processing scripts. This way we are sure we can easily load device data.

## JSON file structure

The JSON structure is though to be easy.

Overall, it is a 3-level dictionary.

Let's consider this snippet:

```
[root@localhost junos_netaudit]# cat opm_Fri_Mar_11_07_01_26_2022/MX1_TORINO_Fri_Mar_11_07_01_48_2022.json
{
    "ospf_neigh": {
        "192.168.12.1": {
            "addr": "192.168.12.1",
            "iface": "ge-0/0/0.0",
            "state": "Full"
        },
        "192.168.13.1": {
            "addr": "192.168.13.1",
            "iface": "ge-0/0/1.0",
            "state": "Init"
        }
    },
    "system_storage": {
        "/dev/gpt/junos": {
            "name": "/dev/gpt/junos",
            "usedperc": 26,
            "avblocks": "28480404"
        },
        "tmpfs": {
            "name": "tmpfs",
            "usedperc": 0,
            "avblocks": "1380792"
        }
    }
}
```

* top level keys (level 1) are commands run on the device
* level 2 keys are table&view keys
* level 3 keys are view fields

As a result, to access a specific value, assuming the JSON maps to a dicitonary called "d", I will use:

```
d[level1][level2][level3]
```

Let's consider the system storage data. In order to access the used percentage of a filesystem, I will have:

* level 1: command name as defined in configuration/commands.yml file (e.g. system_storage )
* level 2: filesystem name, the key defined in tableviews/system_storage.yaml file (where there is a table called system_storage) (e.g. tmpfs)
* level 3: view filed (e.g. usedperc)

This structure brings some advantages:
* first, we know how to locate data as both commands names and view fields were defined by us
* second, it always is a 3-level dictionary. This means that I know that, descending the dictionary tree, I will always find the command first, then the table key and finally the view field

## Non "itemizable" commands

It might happen that some commands are not "itemizable", meaning I cannot split the XML output into multiple items.

This might be the case of the system uptime where the concept of item and key are hard to be applied.

In those cases, we define a fictitious level 2 key called "data". This way we preserve the 3 levels structure.

```
    "system_uptime": {
        "data": {
            "booted": "2w1d 06:28",
            "configured": "2d 04:50"
        }
    }
```


