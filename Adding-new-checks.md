The idea when adding new checks is to avoid the end user to write even a single line of python code.

The chosen approach is to simply have the end user to add a new element to the list of checks inside "configuration/checks.yml" file.

Let's understand how with a step-by-step example.

Currently our checks file has this test defined:

```
- desc : "OSPF states not Full"
  cmd: "ospf_neigh"
  test: "string_equal"
  val: "Full"
  tfield: "state"
```

I want to achieve something equivalent for MPLS interfaces.

Creating a new test is extremely easy.

First, I need to find the command carrying mpls interfaces information.

This can be found
* either by having a look at the defined tables & views in tableviews folder
* or exploring the device audit json output to locate the section with mpls interface information

Here, we choose the second option and we easily find what we need:

```
    "mpls_iface": {
        "fxp0.0": {
            "name": "fxp0.0",
            "state": "Dn"
        },
        "ge-0/0/0.0": {
            "name": "ge-0/0/0.0",
            "state": "Up"
        },
        "ge-0/0/1.0": {
            "name": "ge-0/0/1.0",
            "state": "Up"
        }
    },
```

From there we learn:
* command is mpls_iface
* test field is state and we want it to be equal to Up

Now, to write the test is trivial:

```
- desc : "MPLS interfaces not UP"
  cmd: "mpls_iface"
  test: "string_equal"
  val: "Up"
  tfield: "state"
```

That's it!

Now, imagine you want to verify that FPCs do not cross a certain temperature.

This sounds like a thresholds test.

[[ Test types ]] along with their descriptions and examples are available.

Again, first, we find the data we are interested in:

```
    "chassis_fpc": {
        "0": {
            "slot": "0",
            "state": "Online",
            "temp": "Testing"
        },
        "1": {
            "slot": "1",
            "state": "Empty",
            "temp": null
        },
        "2": {
            "slot": "2",
            "state": "Empty",
            "temp": null
        },
        "3": {
            "slot": "3",
            "state": "Empty",
            "temp": null
        },
        "4": {
            "slot": "4",
            "state": "Empty",
            "temp": null
        },
        "5": {
            "slot": "5",
            "state": "Empty",
            "temp": null
        },
        "6": {
            "slot": "6",
            "state": "Empty",
            "temp": null
        },
        "7": {
            "slot": "7",
            "state": "Empty",
            "temp": null
        },
        "8": {
            "slot": "8",
            "state": "Empty",
            "temp": null
        },
        "9": {
            "slot": "9",
            "state": "Empty",
            "temp": null
        },
        "10": {
            "slot": "10",
            "state": "Empty",
            "temp": null
        },
        "11": {
            "slot": "11",
            "state": "Empty",
            "temp": null
        }
    },
```

From there, we learn cmd 'chassis_fpc' and tfield 'temp'.

Moreover, we want the check to fail if the device values are higher than the threshold.

As a consequence, check will look like this:

```
- desc: "FPC temperature"
  cmd: "chassis_fpc"
  test: "threshold"
  fail: "higher"
  tfield: "temp"
```

Last, we need to be sure we have the threshold defined somewhere.

Inside global_thresholds I have this:

```
ncount: 1
usedperc: 30
temp: 3
mem: 60
```

Threshold 'temp' is there. Please notice threshold name must match the tfield name.

On the other hand, inside device_thresholds I only have specific memory thresholds:

```
mem:
  mx10008_opm: 50
  mx104_opm: 3
  mx204_opm: 12
  mx480_opm: 3
  mx960_opm: 3
```

As a result, global threshold will be used.

As you have seen, in both cases, we were not required to write a single line of code, just to define a new check in a YAML file by specifying 4-5 parameters.
