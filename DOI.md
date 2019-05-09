DOIs are based on the ACL Anthology Identifier.  The current format is:

```
10.18653/v1/acl_id 
```

e.g., 10.18653/v1/P16-1001

(**N.B. ACL has two different DOI prefixes assigned to it.  For most non-legacy DOIs, you should be using (and the code should refer to 10.18653.  The other prefix is 10.3115, which was used by the ACL prior to 2016.**)

Using this scheme, there are two tasks: 
* a task to export this DOI assignation to a CrossRef Import XML format;
* a task to import this DOI assignation into our own ACL Anthology XML format by replacing the input file.

# DOI Export

We assign a digital object identifier (DOI) for each paper published by ACL and export an XML file for DOI registration on [CrossRef](https://doi.crossref.org/servlet/useragent?func=showHome). 

We need to create a new Python script that reads the XML and finds all papers (perhaps per XML file) that do not have DOIs assigned.

From this, we create a file per DOI format, to upload and get DOI assignments.
These cost $1 each (ACL pays).

Example usage:

```bash
$ ./bin/doi/export.py P15 > doi_upload.xml
```

Then, we upload the XML files to [CrossRef](https://doi.crossref.org/servlet/useragent?func=showHome) to finish the registration process. 
After this, CrossRef will email the depositor for the submission status (e.g., successfully registered DOIs).

# DOI Import

We need to write another script to ingest this data.
Suggest use case:

```bash
$ cat doi_export_file.xml | ./bin/doi/import.py
```

The script could infer the Anthology IDs and add them to the XML files, if not already present.
