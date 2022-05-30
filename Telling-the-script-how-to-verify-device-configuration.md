The script provides different ways to verify device configuration meets certain conditions.

Let's go through them.

All those conditions are listed in a file located at 
```
configuration/confchecks.yml
```

## Configuration exists

This is the easiest one.

Here is its definition:
```
- desc: "Router ID configured"
  path: "routing-options/router-id"
```

The script will simply look for all the occurrences of the path "routing-options/router-id".
Simply put, it checks router-id is configured on the device.

As we know, xpath looks for all the matches.
Anyhow, being Junos engineers, we know there only is one router-id configured (in the main routing instance) so we expect xpath to find at most one element.

This check will simply tell if any matching configuration was found.
If so, it will also print how many matches it found.

Here is a sample output:
```
VERIFY: Router ID configured
Matches: 1
        PASS
```

## Nodes are configured with a given value (eq check)

Here, we want to check that all the xpath matches have a given text.

Here is its definition:
```
- desc: "OSPF interface-type p2p where configured"
  path: "protocols/ospf/area/interface/interface-type"
  eq: "p2p"
```

Script extracts all the ospf interface types and checks if they are "p2p"

If not, it will simply tell us the test failed

WARNING 1:
This check expects the extracted node to have an actual text() to extract.

For example:
```
<interface>
    <name>ge-0/0/1.0</name>
    <interface-type>p2p</interface-type>
</interface>
```
Interface-type works as we have a text!

Instead:
```
    <configuration junos:changed-seconds="1653913798" junos:changed-localtime="2022-05-30 05:29:58 PDT">
            <system>
                <services>
                    <ftp>
                    </ftp>
                </services>
            </system>
    </configuration>
```
Node FTP has no text. In this case, we have to use previous check to verify FTP is enabled (actually this is the only verification that makes sense in this case):
```
- desc: "FTP enabled"
  path: "system/services/ftp"
```

Last, check defined as follows:
```
- desc: "Wrong check. Node with no text"
  path: "interfaces/interface"
  eq: "aaa"
```
And corresponding xml looks like:
```
<interface>
    <name>ge-0/0/1</name>
    <unit>
        <name>0</name>
        <family>
            <inet>
                <filter>
                    <input>
                        <filter-name>ok2</filter-name>
                    </input>
                </filter>
                <address>
                    <name>192.168.23.1/31</name>
                </address>
            </inet>
            <mpls>
            </mpls>
        </family>
    </unit>
</interface>
```
Node interface has no text but contains a sub-xml tree.
In this case, check was not defined correctly (this is user responsibility!!!)
Script will warn about this.

WARNING 2:
* it will not tell us what interfaces did not have the desired value.
* remember, xpath only returns matches. This means that if an ospf interface was not assigned any interface-type, this check will miss it and might give a PASS result as all the matches have the right value

This check is used to verify a given value ONLY where that configuration knob is used.
In other words, I can check if a firewall filter applied to interface is called "XXX", but only when a firewall filter was configured in the first place!

EXAMPLES:
First example:
* ge-0/0/0: interface-type p2p
* ge-0/0/1: interface-type p2p
* ge-0/0/2: interface-type p2p
Test PASS

First example:
* ge-0/0/0: interface-type p2p
* ge-0/0/1: interface-type p2p
* ge-0/0/2: interface-type p2mp
Test FAIL

First example:
* ge-0/0/0: interface-type p2p
* ge-0/0/1: interface-type p2p
* ge-0/0/2: no interface-type configured
Test PASS (xpath only matches ge-0/0/0 and ge-0/0/2)

Please take into account those possible scenarios when using this check!

## Expected matches (tot check)

I know for sure that my device must have 3 BGP neighbors.

Check will look like:
```
- desc: "Expected number of BGP neighbors"
  path: "protocols/bgp/group/neighbor/name"
  tot: 3
```

Of course, I might play with xpath to only extract neighbors of a given group:
```
"protocols/bgp/group[name='XXX']/neighbor/name"
```

Sample output:
```
VERIFY: Expected number of BGP neighbors
Matches: 2
Check if the number of occurences is the expected one: 3
        FAIL
```

## Nodes inspection (inspect check)

This checks overcomes the limitation of the "eq" check.

Here is how to define it:
```
- desc: "Logical interfaces inspection"
  path: "interfaces/interface/unit"
  tot: 5
  failid:
    - ../name
    - name
  inspect:
    - node: "filter-name"
      value: "ok"
    - node: "mpls"
```

Let's analyze it.

First, we extract all the configured logical interfaces.
Each match would look like this:
```
<interface>
    <name>ge-0/0/1</name>
    <unit>
        <name>0</name>
        <family>
            <inet>
                <filter>
                    <input>
                        <filter-name>ok2</filter-name>
                    </input>
                </filter>
                <address>
                    <name>192.168.23.1/31</name>
                </address>
            </inet>
            <mpls>
            </mpls>
        </family>
    </unit>
</interface>
```

Then, we tell the script what to inspect.

We have two possibilities.

First one:
```
    - node: "mpls"
```
Here, we simply verify if node "mpls" exists or not.
In other words we check where family mpls is enabled.

Second one:
```
    - node: "filter-name"
      value: "ok"
```
Here, we check if a filter was applied to the IFL and if that filter is called "ok"

This way we overcome the limitation of the "eq" check.
Think about the ospf interface-type check.
Here, xpath will match ospf interface nodes, NOT interface-type nodes.
Assume this scenario:
* ge-0/0/0: p2p
* ge-0/0/1: p2mp
* ge-0/0/2: -
With this check, the script will raise 2 failures:
* ge-0/0/1 does not have the expected value (p2p)
* ge-0/0/2 does not have interface-type configured at all

As you can see in the check definition, we can combine multiple checks. Here, "tot" + "inspect"

With the inspect check, we can also specify a failure identifier.
This way, when a verification fails (e.g. mpls not enabled on an IFL), script will tell us which interface(s) failed.
Let's reconsider the xml tree of a physical interface:
```
<interface>
    <name>ge-0/0/1</name>
    <unit>
        <name>0</name>
        <family>
            <inet>
                <filter>
                    <input>
                        <filter-name>ok2</filter-name>
                    </input>
                </filter>
                <address>
                    <name>192.168.23.1/31</name>
                </address>
            </inet>
            <mpls>
            </mpls>
        </family>
    </unit>
</interface>
```
My check definition includes:
```
  failid:
    - ../name
    - name
```
Here, my failure identifier is the concatenation of two nodes (that of course must have a text!).
Remember xpath matches logical interfaces (up to the "unit" level).
First failid element is "../name". This means, like in unix paths, one level up. As a result, it extracts "ge-0/0/1".
Second element is "name". This time it is the name node at the logical unit level. As a result, it extracts "0".
Combining both elements, script will be able to tell us that interface "ge-0/0/1 - 0" failed the check.

Sample output:
```
VERIFY: Logical interfaces inspection
Matches: 3
Check if the number of occurences is the expected one: 5
        FAIL
Inspecting element
        Node: filter-name , value: ok
                ge-0/0/0 - 0 failed.
                ge-0/0/1 - 0 failed.
                lo0 - 0 failed.
                FAIL
        Node: mpls
                lo0 - 0 failed.
                FAIL
```

