After auditing the devices, for each audit scan, we have a folder containing all the JSON files of the audited devices.

The next script of the audit tool will work on those JSON files so to run small tests and checks to verify given conditions.

The script will also provide a basic output file (text format) telling the user the outcome of the tests/checks.

## Script workflow

Let's see the high level workflow of the script:

```
parse command line arguments
open and validate checks file
validate devices json files
for each check/test:
    run check/test
    print results to report text file
```

## Command line arguments

It is possible to specify command line arguments when running the script.

Here are the currently available command line argument:
* -s: name of the scan to consider. This must be the name of a folder created by the audit script
* -v: option to tell the script to only validate files, without running any test/check

## Running the script

To run the script, simply type:

```
ptyhon3 gen_rep.py -s <existing_folder_name_created_by_audit_script>
```


