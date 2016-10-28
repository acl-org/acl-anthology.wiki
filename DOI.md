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

We assign a digital object identifier (DOI) for each paper published by ACL and export an XML file for DOI registration on [CrossRef](https://doi.crossref.org/servlet/useragent?func=showHome). The task can be found in `lib/tasks/doi_export.rake`.

Usage:
Pass depositor's name and email, proceeding, and the workshops to be ignored (optional) as parameter. Multiple workshops are separated by a whitespace.  Papers from non-ACL publishers will also be skipped. 

```	
# <name, email, whole volume to export, offsets to exclude>

# Export XML for all volumes in W15, except for W15-01 W15-02 W15-03 W15-04 W15-18 W15-19 W15-20 W15-21
$ rake export:doi_single['name','name@email.com','W15','W15-01 W15-02 W15-03 W15-04 W15-18 W15-19 W15-20 W15-21']

# Export XML for all volumes in P15
$ rake export:doi_single['name','name@email.com','P15']
```

The saved data will be exported to the folder `export/doi` and each volume will be in a single CrossRef Import format XML file. Next, we upload the XML files on [CrossRef](https://doi.crossref.org/servlet/useragent?func=showHome) to finish the registration process. After this, CrossRef will email the depositor for the submission status (e.g., successfully registered DOIs).

# DOI Import
We inject the generated DOIs (as an XML element \<doi\>...\</doi\>) into the Anthology ACL XML files under `import` folder, allowing the DOIs to be imported to the database. The task can be found in `lib/tasks/doi_inject.rake`.  Note that the `import:xml` rake command needs to be re-executed for the DOIs to show up in the database and in the application views.

Usage:
Please specify the proceeding and the workshops that should be skipped (optional) in the parameter. Multiple workshops are separated by a whitespace. Papers from non-ACL publishers (specified in the second argument), and papers already having DOIs in the ACL Anthology XML input will also be skipped.  The usage roughly follows the previous DOI export format.

```    
rake import:doi['W15','W15-01 W15-02 W15-03 W15-04 W15-18 W15-19 W15-20 W15-21']
rake import:doi['P15'] 
```
