This script aims at verifying if the configuration is "well-built"
By "well-built" we mean it is compliant with some user-provided conditions.

For example, "All the OSPF interfaces have interface-type p2p".

## Script workflow
 Let's go through a high level workflow of the script:

```
parse command line argument(s)
load configuration files
create output folder
load devices file
load configuration checks file
for each device:
    connect to device
    for each configuration check:
        verify configuration
    print results into a text file
```

## Command Line Arguments

It is possible to specify command line arguments when running the script.

Here are the currently available command line argument:

    -r: specify a role. For example, with "-r pe" only PE devices will be audited. If omitted, all the devices will be audited.

## Running the script

To run the script simply type:

```
python3 audit.py [-r <role>]
```

## Output file

Every time we run the script, it will create a folder where it will store all the results for the verified devices.

Let's assume I have a network with 3 devices.

After running the script, I have a folder with 3 text files:

```
[root@localhost junos_netaudit]# ls sanity_conf_check_opm_Mon_May_30_08_53_32_2022/
MX1_TORINO_Mon_May_30_08_53_32_2022.txt  MX2_MILANO_Mon_May_30_08_53_33_2022.txt  MX3_GENOVA_Mon_May_30_08_53_34_2022.txt
```

Folder name is the concatenation of "sanity_conf_check_", role (or 'all' if not specified) and the time the script was run.

Similarly, each file name is the concatenation of device name and the time the script started working on that device.

This allows to run the script multiple times on the same devices without the risk to overwrite previous files.
