# Basic steps to ingestion

1. Ensure that the submitted files have a correct prefix
1. Create the XML file
1. Insert the XML file into the ingestion directory
1. Ingest the XML file 
1. Rename and move the .pdfs and other auxiliary files to their appropriate places
1. Create the bibliographic files

There are other steps that are needed for certain types of files and functions.  We may add additional documentation on how to do this.

1. Auxiliary files (posters, presentations, datasets, software, external links and videos)
1. Apache Solr: Enabling search to function properly after ingesting new files (see [Indexing: Solr](https://github.com/acl-org/acl-anthology/wiki/Indexing:-Solr---Jetty-on-the-server).)
1. Exporting and Importing DOIs (see [DOI](https://github.com/acl-org/acl-anthology/wiki/DOI).)
1. Adding new acronyms to the venue abbreviation tables (see [Minor Notes: Adding Venues](https://github.com/acl-org/acl-anthology/wiki/Minor-notes:-Adding-venues,-Updating-the-popular-pages).)
1. Starting ingestions for a new year, updating the home page.
1. Updating Special Interest Group listings.

# Tutorial given the NoDaLiDa 1999 cdrom files

An example archive that is similar to the ones that the conference organizers would give to the people responsible for ingestion can be found here: [NoDaLiDa 1999 Example](https://github.com/WING-NUS/acl/files/748603/proceedings_cdrom.zip). In this archive there is a "master" .bib file called "cdrom/NODALIDA-1999.bib" which is the file we will use to generate the necessary .xml file for ingestion.

Note that the cdrom files are typical of an ingestion coming from STARTv2 (softconf.com), ACL's current favored conference management system.  In certain cases, an ACL Anthology XML formatted file may be provided by the event, proceedings organizer (see [the contributors documentation](https://aclanthology.info/contributors) and [the FAQ](https://aclanthology.info/FAQ).)

### Ensure that the submitted files have a correct prefix

The ACL Anthology editor maintains a public worksheet to track which events are tied to which prefixes.  Generally, the identifiers are given in serial order, and large venues are accorded their own lettered prefix, and smaller venues associated with the 'W' prefix.  For more details on the naming convention, see [the contributors documentation](https://aclanthology.info/contributors) available in the footer of the current Anthology, under *File Naming*.  In the public worksheet there is a listing of events that have yet to be ingested and another worksheet on those events that have been finished.

The current public worksheet is linked to from the footer of the Anthology, currently at http://bit.ly/aclAnthologyQ

### Create the XML file

We can implement the transformation using the script you can find in this repository under "tools/anthoBibs2xml.pl". Call `perl anthoBibs2xml.pl NODALIDA-1999.bib > W99-10.xml`. What does "W99-10" stand for? This is the file that contains all the **W**orkshop proceedings for 19**99**, where NoDaLiDa is the **10**th designated workshop.  The `W99-10` prefix can be also found within in the `NODALIDA-1999.bib` master bib file by looking at any of the `url` lines, when the proceedings have been correctly prepared (it show line up with the correct prefix from Step 1):

```
@InProceedings{amble:2000:NODALIDA,
  author    = {Amble, Tore},
  title     = {BusTUC--A natural language bus route adviser in Prolog},
  booktitle = {Proceedings of the 12th Nordic Conference of Computational Linguistics (NODALIDA 1999)},
  month     = {December},
  year      = {2000},
  address   = {Trondheim, Norway},
  publisher = {Department of Linguistics, Norwegian University of Science and Technology, Norway},
  pages     = {1--12},
  url       = {http://www.aclweb.org/anthology/W99-1001}
}
```

The output of the `anthoBibs2xml.pl` script creates the Anthology XML file as output from BibTeX, but it sometimes fails and you need to check its results.  It will sometimes output problematic lines on standard error, or create incorrect entity encodings silently when there are conflicting entity references; hence a manual check of 1) author diacritics and 2) title capitalization, is usually necessary.

### Validate the XML file
If you want to check that the creation of the XML file worked or if you want to ingest an XML file that was created in a way that is different from the one described here, we recommend you validate the file against our tentative schema. It can be found under import/schema.rng . A file can be tested for validity by calling:

`xmllint --relaxng schema.rng --noout <filename>`

### Insert the XML file into the ingestion directory

To compile an ingestion file, XML files used by the current Anthology only use amalgams of a series of individual component volume or event XML files that logically fall under the same prefix and year.  E.g., for the example `W99-10.xml` output is one volume within the `W99.xml` series.  The `W99.xml` series compiles all publications due to the events in the W99 series (https://github.com/acl-org/acl-anthology/blob/master/import/W99.xml): as of Jan 2018, there are 10 events, of which the NoDaLiDa 1999 workshop is the last one that was assigned.

In general the result must always be a file with a three character name of the form "letter indicating the conference + 2 numbers indicating the year". Once we have generated the .xml file, we move it to our server under `path_to_aclanthology_repository/import/`.

### Ingest the XML file 

We then have to import the file content. We can do this by calling (in the main folder of the repository): `rake import:xml[true,W99]`. In the general case we can replace "W99" with the name of the conference we are ingesting.  This command inserts the contents into the rails database (so individual papers can be found if one knows the direct URL), but another rake command needs to be run to have the ingestion be reflected in the venues for discovery (e.g., browsing the "99" link on the front page of the Anthology for the "W" series.  More details on this are in this wiki under [Seeding: Venues and Events](https://github.com/acl-org/acl-anthology/wiki/Seeding:-Venues-and-Events)

```
$ rake import:venues; rake import:events;
```

Finally, you might want to reindex SOLR to include the new papers in the search results. To do that, you need to run the following command:

```
rake acl:reindex_solr
```

### Rename and move the .pdfs and other auxiliary files to their appropriate places

The actual PDF files and the BibTeX files are also generated by the `cdrom.tgz` exports created by softconf.  Typically they are found in the same `proceedings/cdrom/` subdirectory.  There is usually a full volume PDF -- e.g., `NODALIDA-1999.pdf` and separate `pdf` and `bib` subdirectories containing the component files.  

These files need to be renamed to use the Anthology naming format.  A sample of relevant commands are:

```
mv NODALIDA-1999.pdf W99-10.pdf
mv bib/NOLALIDA00.bib W99-1000.bib
mv pdf/NOLALIDA00.pdf W99-1000.pdf
```

The PDF files for the conference are currently being stored inside the `public/pdf` directory.  
If the import file is called `W99`, then all files should be placed inside the `public/pdf/W/W99/` subdirectory.
Mirrors can serve from the `public/` directory, but the actual Anthology should serve the files through the indirection service properly installed on the ACL main website, using the URL prefix `http://aclweb.org/anthology/`.  

### Create the bibliographic files

```
rake export:all_volumes[U17-1]
for n in {000..016}; do rake export:all_papers[U17-1$n]; done
```
n.b. 000 should be 00 for workshops since their IDs are in the tens instead of hundreds. Replace 016 with the actual last paper number.