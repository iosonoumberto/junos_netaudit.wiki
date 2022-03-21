The core functionality of the audit tool is to retrieve information from network devices.

This is done by leveraging a NETCONFoverSSH connection between the host running the tool and juniper devices.

Data is retrieved by running RPCs against juniper devices.

PyEz offers a smart way to run RPC and only extract needed data.

## Table & View

Data is extracted using PyEz tables and views.

Please refer to Juniper official documentation to understand what operation tables and view are and how to write them: https://www.juniper.net/documentation/us/en/software/junos-pyez/junos-pyez-developer/topics/concept/junos-pyez-tables-and-views-overview.html .

Additionally, you can refer to this step-by-step tutorial : https://github.com/iosonoumberto/python_juniper_pyez/blob/master/pdfs/workshop_pyez_table_view_1.pdf 

## Table & view example

Let's consider this example:

```
bgp_summary:
 rpc: get-bgp-summary-information
 item: bgp-peer
 key: peer-address
 view: BGPSummView

BGPSummView:
 fields:
  peer: peer-address
  state: peer-state
  flap: flap-count
```

This table and view extracts and models BGP information.

Specifically, it will run the "get-bgp-summary-information" RPC which is the RPC equivalent of the CLI command "show bgp summary".

It will take the RPC XML output and split it into repetitive patterns (items) delimited by the "bgp-peer" tag.

Inside each item, it will use peer-address as unique key.
Finally, for each item, it will extract all the data specified within the view.

In the example above:
* peer-address is mapped to a variable called peer
* peer-state is mapped to a variable called state
* flap-count is mapped to a variable called flap-count

As a result, BGP summary information will be organized in a dictionary.

Here a possible structure of that dictionary:

```
"1.1.1.1":
    peer-address: "1.1.1.1"
    peer-state: "Established"
    flap-count: 0
"2.2.2.2":
    peer-address: "2.2.2.2"
    peer-state: "Active"
    flap-count: 2
```

As you can see, each "top-level" key is a BGP neighbor of the device.

For each neighbor, we have all the information specified within the view.

By using Tables & Views we can easily extract data from any Junos command and specify what we are interested in.

The actual parsing and data extraction is performed, under the hoods, by PyEz. We are not required to write the parsing logic, just to define what we want to extract.

## Where to store table&views files

All the files must be saved into a folder called tableviews.

That folder contains all the yaml files specifying how to extract data for a given command.

In order to integrate/add a new command, we simply need to create the YAML file defining the table&view and save it in the appropriate folder.

Please refer to [[ Audit Commands file ]] to understand how to enable a command (a table&view) and which conditions must be met.

## Non standard commands

It might happen that some Juniper commands do not have a RPC or provide an invalid XML output.

Those scenarios are very rare.

Anyhow, if it happens, those commands are treated in an ad-hoc way, hence not relying on tables & views.