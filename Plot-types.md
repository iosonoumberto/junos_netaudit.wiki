The tool aims at providing different plots to cover several use-case.

Here we list the currently available ones.

##Simple line, specific field (per-device images)

With this type of plot we can solve requests like "plot RE0 memory over time".

Plot is defined in yaml format:

```
- desc: "RE0 memory"
  img_name: "re0_mem"
  devices: ['MX1_TORINO']
  data: "re_1re->0->mem"
  test: "simple_line_specific"
  ylabel: "RE memory %"
```

Let's understand what different options mean:
* desc, plot description and title
* img_name: name used when saving the image
* devices: list of devices I want to plot. If missing, tool will create an image for any device within historic file. Tool creates one separate image for each device.
* data: path to find the data to be plotted within the audit json file
* test: test type
* ylabel: what y-axis data represents (what data represents)

A bit more about data.
Here, we have:
```
  data: "re_1re->0->mem"
```

That path MUST exist within devices audit json files.
For example:
```
{
    ...
    "re_1re": {
        "0": {
            "status": "OK",
            "model": "RE-VMX",
            "sn": "363bd1ba-df",
            "mem": "11"
        }
    },
}
```

##Simple line, multiple (per-device images)

Unlike previous use-case, here we do not want to plot one specific "trend" but all the available trends for a specific field.

Let me be clearer.

Consider this snippet of an usit json file:

```
    "system_storage": {
        "/dev/gpt/junos": {
            "name": "/dev/gpt/junos",
            "usedperc": 26,
            "avblocks": "28526674"
        },
        "tmpfs": {
            "name": "tmpfs",
            "usedperc": 0,
            "avblocks": "1380816"
        }
    },
```

Before, we were able to plot, for example, /dev/gpt/junos used percentage.

Here, we still want to plot used percentage but for all the audited filesystems (in this case two: /dev/gpt/junos and tmpfs).

Similarly, we might use this plot type to get a plot with temperature evolution for all the FPCs of a device.

Again, plot is defined in YAML format:

```
- desc: "system storage use"
  img_name: "sys_stor_use"
  devices: ['MX1_TORINO']
  data: "system_storage->usedperc"
  test: "simple_line_multi"
  ylabel: "used %"
```

The only difference here is the "data" field.
Unlike, the previous use case where we had 3 elements making the path (level 1, level 2, level 3), here, we only have 2 (level 1, level 3) as the tool will loop over all the available "level 2" keys.
