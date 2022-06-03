There i a specific tool to plot data we have collected during the audit phase.

It relies on matplotlib.

Currently, script does not have any command line argument.

It simply reads "what to plot" from a YAML file.

Tool gets data to be plotted thanks to a file called:

```
configuraiton/historic.yml
```

The file looks like this:
```
[root@localhost junos_netaudit]# cat configuration/historic.yml
MX1_TORINO:
- opm_Fri_Jun__3_03_47_13_2022/MX1_TORINO_audit_Fri_Jun__3_03_47_39_2022.json
- opm_Fri_Jun__3_03_49_32_2022/MX1_TORINO_audit_Fri_Jun__3_03_49_59_2022.json
- opm_Fri_Jun__3_03_51_31_2022/MX1_TORINO_audit_Fri_Jun__3_03_51_58_2022.json
MX2_MILANO:
- opm_Fri_Jun__3_03_47_13_2022/MX2_MILANO_audit_Fri_Jun__3_03_48_27_2022.json
- opm_Fri_Jun__3_03_49_32_2022/MX2_MILANO_audit_Fri_Jun__3_03_50_46_2022.json
- opm_Fri_Jun__3_03_51_31_2022/MX2_MILANO_audit_Fri_Jun__3_03_52_45_2022.json
MX3_GENOVA:
- opm_Fri_Jun__3_03_47_13_2022/MX3_GENOVA_audit_Fri_Jun__3_03_48_53_2022.json
- opm_Fri_Jun__3_03_49_32_2022/MX3_GENOVA_audit_Fri_Jun__3_03_51_12_2022.json
- opm_Fri_Jun__3_03_51_31_2022/MX3_GENOVA_audit_Fri_Jun__3_03_53_12_2022.json
```

For each device, we have list of audit file.

Everytime we use the audit tool, a new line, for each audited device, is added to this file so that we can keep track of all the available data for devices.