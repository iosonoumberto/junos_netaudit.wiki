# **Why YAML?**

It is now required, but a nice to have, to know Python and how to code in Python.

End users MUST understand how to write YAML files.

YAML is a markup language that allows us to represent basic data structures like lists and dictionaries in a text format.

The main advantage of using a YAML formatted file is the possibility to have its content mapped to a well-defined Python data structure with minimal-to-zero effort.

By doing so, we remove the need to develop/design a parsing logic to understand tool configuration/input files.

As a result, all the configuration and input files are required to be written in YAML.

**# YAML and data structures**

It is fundamental to understand how to write lists and dictionaries in YAML.

Lists are just a sequence of elements. We might think of lists as arrays.

Here is an example of list in YAML format:

```
---
- turin
- paris
- london
```

When loaded into python, that file will automatically be mapped to a type list variable.

Dictionaries, instead, are a collection of key:values pairs. We might think of them like hash tables.

Here is an example of dictionary in YAML format:

```
---
turin: 21
milan: 20
london: 30
```

In the above example, turin, milan and london are keys.

When loaded in python, that filw will automatically be mapped to a type dict variable.

Assuming that variable to be called "d", then, in order to access a specific value we will simply need to use d[<key>] (e.g. d['turin'] that gives 21)

Of course, it is possible to mix lists and dictionaries in order to create more complex data structures.

For example:

```
---
router1:
   ip: 1.1.1.1
   cards:
       - MPC10
       - MPC7
router2:
   ip: 2.2.2.2
   cards: [ 'MPC5', 'MPC7', 'MSMPC']
```

In the above example:
* we have a dictionary
* dictionary has two keys: router1 and router2
* each key contains another dictionary
* this other dictionary has two key: ip and cards
* key ip has the ip address of the device as value
* key cards has a list of cards equipped on the router

Please notice, there are two ways to define lists:
* using "-" with one element per line
* using "[...]" with all the elements between square brackets, separated by a comma ","


