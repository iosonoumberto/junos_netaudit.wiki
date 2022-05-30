The configuration validation script retrieves device configuration, then performs some verification to check whether everything is configured as expected or not.

Relevant configuration portions are extracted via XPATH.

XPATH is a way to specify path across XML trees.
The end user is required to know basic XPATH in order to use this tool.

## XPATH basics

Let's suppose to have this XML object

```
    <configuration junos:changed-seconds="1653912956" junos:changed-localtime="2022-05-30 05:15:56 PDT">
            <protocols>
                <ospf>
                    <area>
                        <name>0.0.0.0</name>
                        <interface>
                            <name>ge-0/0/0.0</name>
                            <interface-type>p2p</interface-type>
                        </interface>
                        <interface>
                            <name>ge-0/0/1.0</name>
                            <interface-type>p2p</interface-type>
                        </interface>
                        <interface>
                            <name>lo0.0</name>
                            <passive>
                            </passive>
                        </interface>
                    </area>
                </ospf>
            </protocols>
    </configuration>
```

With XPATH we specify the path to follow along the tree in order to reach, and extract, interesting elements.

For example, with
```
"/protocols/ospf/area/interface/name"
```
we are going to extract all the configured ospf interfaces. As a result, we will obtain a list of 3 elements (3 xml nodes).

To get the actual text of the nodes (interface name, e.g. ge-0/0/0.0) we have to use
```
"/protocols/ospf/area/interface/name/text()"
```

We can tell xpath to take or avoid certain branches.
For example, we want to extract interface-type but we do not want to consider lo0 interface.
As a result, our xpath becomes
```
"/protocols/ospf/area/interface[name!='lo0.0']/interface-type/text()"
```

Similarly, assuming router has multiple ospf areas configured, we might extract data for for are 0
Xpath would be
```
"/protocols/ospf/area[name='0.0.0.0']/interface/interface-type/text()"
```