We allow for the papers and volumes of the anthology be exported to various format for both referencing and importing into different digital libraries. All export functions are under the export namesapce and are called like this: `rake export:function['arguments']`. All output files are found in the `export` folder. Depending on file types, exports will be saved in different sub-directories.

# Master commands
Warning: as convenient they as are, these will be very slow!!!
```
$ rake export:all_papers
$ rake export:all_volumes
$ rake export:all_xmls
```
For individual items:
```
$ rake export:all_papers[W12-1001]
$ rake export:all_volumes[W12-10]
```
# XML Export
We allow export of all information in the ACL database to xml files in different formats. This can be used to backup the database or move it to a new webpage. The task can be found in `lib/tasks/xml_export.rake`.

To export the data:
```
$ rake export:xml
$ rake export:xml_single
$ rake export:xml_all
```
The saved data will be exported to a the folder export.
The first command exports the anthology in the standard xml file: E12.xml
The second one exports each individual volume in a single xml file: E12-1.xml
The third command exports the full anthology into a single xml file: acl_anthology.xml

# Bib and DBLP Export
The code can be found in `lib/tasks/bib_export.rake` (As of writing, there MAY be some files that cannot be exported due to some problems with Bibutils). 

To start the export, this 2 commands should be run FIRST as the other exports rely on them:
```
$ rake export:paper_modsxml
$ rake export:volume_modsxml
```
After that, we can run all of the following commands in any order you prefer:
```
$ rake export:paper_bib
$ rake export:paper_ris
$ rake export:paper_endf
$ rake export:paper_word
$ rake export:volume_bib
$ rake export:volume_ris
$ rake export:volume_endf
$ rake export:volume_word
$ rake export:volume_dblp
```
You can also run all these commands with arguments to export for a specific paper or volume:
```
$ rake export:paper_bib['D12-1002']
$ rake export:volume_bib['D12-1']
```

# ACM
The export is according to [this instructions](http://www.acm.org/publications/icps-instructions/). The output will be one csv file and one zip containing pdfs of all the papers in EACH volume. The task can be found in `lib/tasks/acm_export.rake`

To export only the zip or csv file for E13-1:
```
$ rake export:acm_volume_zip["E13-1"]
$ rake export:acm_volume_csv["E13-1"]
```
To export zip or csv files for all volumes in the anthology:
```
$ rake export:acm_full["zip"]
$ rake export:acm_full["csv"]
```
To export everything in one line:
```
$ rake export:acm_full
```
!Warning: The full exports, especially the zip export are very heavy and will take a while to finish.