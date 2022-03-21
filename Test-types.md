There are different type of tests we can run against devices collected data.

Currently, available tests are:
* string_equal
* threshold
* device_distribution
* global_distribution
* total
* total_filtered
* basic_stats
* empty

## string_equal

This check verifies that a given test filed has the expected value.

Let's consider this example:

```
- desc : "OSPF states not Full"
  cmd: "ospf_neigh"
  test: "string_equal"
  val: "Full"
  tfield: "state"
```

This check will verify if there are any OSPF neighbors not in Full state.

The check will work as follows:
1. for each device in the provided scan (scan is a command line argument), extract the command data (level 1 key: ospf_neigh)
2. loop over the elements under the level 1 key (level 2 key: neighbor address)
3. verify if the test field value is equal to Full

For example, inside JSON for a given device we have:

```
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
```

In this case, the check will fail for neighbor 192.168.13.1.

The script will detect this and will report it in the report file.

## threshold

This test aims at verifying that a given value is below/above a threshold

Let's consider this example:

```
- desc: "Routing Engine memory buffer below threshold"
  cmd: "re_1re"
  test: "threshold"
  fail: "higher"
  tfield: "mem"
```

This test will check the routing engine memory is not higher than a given threshold.

Please refer to [[ How to manage thresholds ]]  to understand how to deal with thresholds.

Check will fail based on the "fail" key:
* if "fail" is "higher", then check will fail if device value is higher than the threshold
* if "fail" is "lower", then check will fail if device value is lower than the threshold

The check will work as follows:
1. for each device in the provided scan (scan is a command line argument), extract the command data (level 1 key: ospf_neigh)
2. loop over the elements under the level 1 key (level 2 key: neighbor address)
3. verify if the test field value is higher/lower than the threshold

For example, inside JSON for a given device we have:

```
    "re_1re": {
        "0": {
            "status": "OK",
            "model": "RE-VMX",
            "sn": "03264328-95",
            "mem": "11"
        }
    },
```

If 11 is higher than the threshold, the script will detect it and report it.

This check also allows the possibility to restrict the verification to some level 2 keys only.

Here is an example:

```
- desc: "Storage filesystem free space"
  cmd: "system_storage"
  test: "threshold"
  fail: "lower"
  tfield: "usedperc"
  interest: ['/dev/gpt/junos']
```

The new key, 'interest', specifies the level 2 keys (in this case they represent filesystems) we want to run the test against.

Interest is a list: elements are listed within square brackets, separated by a comma.

As a result, if our device json looks like this:

```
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
    },
```

the script will ignore the tmpfs filesystem as it is not part of the 'interest' list.

## device_distribution

This check provides the distribution of a given test field on a per-device basis.

Here is an example:

- desc: "BGP states distribution"
  cmd: "bgp_summary"
  test: "device_distribution"
  tfield: "state"

This check will tell us how many neighbors are in Established state, how many ones in Active state, how many ones in Connect state and so on.

The check will work as follows:
1. for each device in the provided scan (scan is a command line argument), extract the command data (level 1 key: ospf_neigh)
2. loop over the elements under the level 1 key (level 2 key: neighbor address)
3. populate a support dictionary keeping track of the occurrences of the different found values

Assuming to have this in a device json file:

```
    "bgp_summary": {
        "2.2.2.2": {
            "peer": "2.2.2.2",
            "state": "Established",
            "flap": "2"
        },
        "3.3.3.3": {
            "peer": "3.3.3.3",
            "state": "Established",
            "flap": "3"
        },
        "4.4.4.4": {
            "peer": "4.4.4.4",
            "state": "Active",
            "flap": "0"
        }
    },
```

the script will tell us:
* established: 2
* active: 1

## global_distribution

This check provides the distribution of a given test field on a global basis.

Here is an example:

```
- desc: "BGP global states distribution"
  cmd: "bgp_summary"
  test: "global_distribution"
  tfield: "state"
```

This check will tell me the number of Estabished, Active, Connect, etc... sessions across all the devices.

The check will work as follows:
1. for each device in the provided scan (scan is a command line argument), extract the command data (level 1 key: ospf_neigh)
2. loop over the elements under the level 1 key (level 2 key: neighbor address)
3. populate a support dictionary keeping track of the occurrences of the different found values
4. the same support dictionary is used for all the devices so to obtain global data

Let's consider I have audited 3 devices:

```
device 1

    "bgp_summary": {
        "2.2.2.2": {
            "peer": "2.2.2.2",
            "state": "Established",
            "flap": "2"
        },
        "3.3.3.3": {
            "peer": "3.3.3.3",
            "state": "Established",
            "flap": "3"
        },
        "4.4.4.4": {
            "peer": "4.4.4.4",
            "state": "Active",
            "flap": "0"
        }
    },

device 2

    "bgp_summary": {
        "1.1.1.1": {
            "peer": "1.1.1.1",
            "state": "Established",
            "flap": "2"
        },
        "3.3.3.3": {
            "peer": "3.3.3.3",
            "state": "Established",
            "flap": "0"
        }
    },

device 3

    "bgp_summary": {
        "1.1.1.1": {
            "peer": "1.1.1.1",
            "state": "Established",
            "flap": "3"
        },
        "2.2.2.2": {
            "peer": "2.2.2.2",
            "state": "Established",
            "flap": "0"
        }
    },
```

the result will be:
* Established: 6
* Active: 1

## total

This check returns the total amount of level 2 keys (table & view key) of a given command on a per-device basis.

Here is an example:

```
- desc: "Number of Bfd Sessions"
  cmd: "bfd_session"
  test: "total"
```

This checks return the total amount of BFD sessions on every device.

The check will work as follows:
1. for each device in the provided scan (scan is a command line argument), extract the command data (level 1 key: ospf_neigh)
2. count the level 2 keys

## total_filtered

This check returns the total amount of level 2 keys (table & view key) of a given command on a per-device basis and based on the value of a test field.

Here is an example:

```
- desc: "Number of Established BGP sessions"
  cmd: "bgp_summary"
  test: "total_filtered"
  tfield: "state"
  val: "Established"
```

Unlike the "total" test, it will not print the number of BGP sessions per device.

Here, it will only print the total number of Established sessions per device.

The check will work as follows:
1. for each device in the provided scan (scan is a command line argument), extract the command data (level 1 key: ospf_neigh)
2. loop over level 2 keys
3. if the level 3 key (tfield) has the expected value, then increase the total counter

## basic_stats

This check provides basic statistics for a given test field.

Those basic statistics include maximum, minimum and average values.

Here is an example:

```
- desc: "Basic stats for Active system memory"
  cmd: "system_memory"
  test: "basic_stats"
  tfield: "act"
  unit: "%"
```

This check will work on system memory data (system_memory command) and will compute max, min, avg values for the active memory (act, as defined in the corresponding table&view).

Unit is an optional field that can be used to tell the script to strip the '%' character so to be able to work with numbers.

The check will work as follows:
1. for each device in the provided scan (scan is a command line argument), extract the command data (level 1 key: ospf_neigh)
2. once we have data for all the devices we extract max, min and avg

If my scan includes three devices, then the script will tell me:
* the device with the highest active memory
* the device with the lowest active memory
* the average active memory among all the devices

## empty

This check verifies if a given level 1 key (command) is an empty dictionary or not.

Here is an example:

```
- desc: "Core dumps existence"
  cmd: "core_dump"
  test: "empty"
```

This check verifies there a re no core dumps.

The check will work as follows:
* extract data from device
* if dictionary d[level-1-key] is not empty, check fails

In case of failures, details are printed.

In the above example, exiting core dumps are printed in the report file.