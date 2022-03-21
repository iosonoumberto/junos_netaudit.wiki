After gen_rep script completed, a report text file is generated

Let's see what we can find in that file.

## Check failures

If a check fails, it will be reported

For example, this is the result of check verifying all the ospf neighbors are in Full state:

```
>>> CHECK RESULT FOR OSPF states not Full

The following items failed : ['mx1_re']

Details:
  mx1_re
        addr - 192.168.13.1
        iface - ge-0/0/1.0
        state - Init
        ----
```

The check failed on device mx1_re.

The script also prints the failed neighbors (if more than one)

## No command data

It might happen that one or more devices do not have the data the check is looking for.

For example, let's imagine I want to count all the BFD sessions I have on my devices.

It could be that some devices do not have BFD configured.

If so, the script reports missing data on a device:

```
>>> CHECK RESULT FOR Number of Bfd Sessions

  - mx1_re : 2

The following devices had no data: ['mx2_re', 'mx3_re']
```

## Invalid/missing data to compute statistics

When running a basic_stats test type (min, max, avg), it might happen that not all the devices have valid data.
For example, I might have 3 devices but
* one of them does not have the test field value I'm looking for (invalid/missing value)

If so, the script logic is able to detect these scenarios and exclude those "bad" values without having the script to fail.

At the same time, when reporting statistics it will tell the user over how many devices the average was computed.

```
>>> CHECK RESULT FOR Basic stats for Active system memory

!!! warning: it was not possible to process all the data !!!

WARNING: basic stats - Basic stats for Active system memory - could not extract stats value : a , device : mx1_re
        could not convert string to float: 'a'

MAX value -> device mx2_re : 1.0%
MIN value -> device mx2_re : 1.0%
AVG value -> 1.0%
         computed over 2 devices

```
In that case, average was computed over 2 devices only. This way the user knows 1 device had some issues with its data.

The script tells us more. We learn that mx1_re json file, somehow, had value "a" at the ['system_memory']['act'] position.

## Logic warnings

Script is designed so to make large use of try/except blocks in order to intercept possible errors and avoid the script to abort suddenly.

Checks logic, for example, verify data is consistent and, if not, raise a warning to the user.

Let's consider a threshold test for FPC temperature.

The audit script collected data for all the FPCs. However, empty slot will not include temperature information.

The device JSON will look like this:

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

As you can see, empty slots show temp equal to null.

Moreover, even the only online slot does not have an integer value as expected. It shows "Testing".

When checking the report we find this:

```
>>> CHECK RESULT FOR FPC temperature

!!! warning: it was not possible to process all the data !!!

WARNING: threshold - FPC temperature - mx1_re - 0 logic failed.
        could not convert string to float: 'Testing'
WARNING: threshold - FPC temperature - mx1_re - 1 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx1_re - 2 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx1_re - 3 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx1_re - 4 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx1_re - 5 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx1_re - 6 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx1_re - 7 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx1_re - 8 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx1_re - 9 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx1_re - 10 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx1_re - 11 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx2_re - 0 logic failed.
        could not convert string to float: 'Testing'
WARNING: threshold - FPC temperature - mx2_re - 1 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx2_re - 2 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx2_re - 3 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx2_re - 4 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx2_re - 5 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx2_re - 6 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx2_re - 7 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx2_re - 8 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx2_re - 9 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx2_re - 10 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx2_re - 11 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx3_re - 0 logic failed.
        could not convert string to float: 'Testing'
WARNING: threshold - FPC temperature - mx3_re - 1 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx3_re - 2 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx3_re - 3 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx3_re - 4 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx3_re - 5 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx3_re - 6 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx3_re - 7 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx3_re - 8 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx3_re - 9 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx3_re - 10 logic failed.
        float() argument must be a string or a number, not 'NoneType'
WARNING: threshold - FPC temperature - mx3_re - 11 logic failed.
        float() argument must be a string or a number, not 'NoneType'

Nothing failed
```

Report shows two kinds of warnings:
* one is for null temperature, missing values
* one is for invalid values, "Testing". The threshold test is designed to work with float numbers. As "Testing" cannot be converted to a float, it shows the warning