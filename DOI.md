# DOI Export

We assign a digital object identifier (DOI) for paper published by ACL and export an XML file for DOI registration on [CrossRef](https://doi.crossref.org/servlet/useragent?func=showHome). The task can be found in `lib/tasks/doi_export.rake`.

Usage:
Pass depositor's name and email, proceeding, and the workshops to be ignored (optional) as parameter. Multiple workshops are separated by a whitespace.  Papers from non-ACL publishers will also be skipped. 

```	
$ rake export:doi_single['name','name@email.com','W15','W15-01 W15-02 W15-03 W15-04 W15-18 W15-19 W15-20 W15-21']
$ rake export:doi_single['name','name@email.com','P15']
```

The saved data will be exported to the folder export/doi and each volume will be in a single xml file. Next, we upload the xml files on [CrossRef](https://doi.crossref.org/servlet/useragent?func=showHome) to finish the registration process. After this, CrossRef will email the depositor for the submission status (e.g., successfully registered DOIs).

# DOI Import
We inject the generated DOIs (as an XML element \<doi\>...\</doi\>) into the XML files under import folder, allowing the DOIs to be imported to the database. The task can be found in `lib/tasks/doi_inject.rake`.

Usage:
Please specify the proceeding and the workshops that should be skipped (optional) in the parameter. Multiple workshops are separated by a whitespace. Papers from non-ACL publishers and papers already having DOIs will also be skipped.

```    
rake import:doi['W15','W15-01 W15-02 W15-03 W15-04 W15-18 W15-19 W15-20 W15-21']
rake import:doi['P15'] 
```
