# Basic steps to ingestion

1. Ensure that the submitted files have a correct prefix
1. Create the XML file
1. Insert the XML file into the ingestion directory
1. Ingest the XML file 
1. Move the .pdfs and other auxiliary files in the the appropriate place

# Tutorial given the NoDaLiDa 1999 cdrom files

An example archive that is similar to the ones that the conference organizers would give to the people responsible for ingestion can be found here: [NoDaLiDa 1999 Example](https://github.com/WING-NUS/acl/files/748603/proceedings_cdrom.zip). In this archive there is a "master" .bib file called "cdrom/NODALIDA-1999.bib" which is the file we will use to generate the necessary .xml file for ingestion.

We can implement the transformation using the script you can find in this repository under "tools/anthoBibs2xml.pl". Call `perl anthoBibs2xml.pl NODALIDA-1999.bib > W99-10.xml`. What does "W99-10" stand for? This is the file that contains all the *W*orkshop proceedings for 19*99*, where NoDaLiDa is the *10*th designated workshop.  For more details on the naming convention, see [the contributors documentation)[https://aclanthology.coli.uni-saarland.de/contributors), under *File Naming*.

In general the result must always be a file with a three character name of the form "letter indicating the conference + 2 numbers indicating the year". Once we have generated the .xml file, we move it to our server under `path_to_aclanthology_repositiory/import/`.

Finally we have to import the file content. We can do this by calling (in the main folder of the repository): `rake import:xml[true,W99]`. In the general case we can replace "W99" with the name of the conference we are ingesting.

The PDF files for the conference are currently being stored inside the `public/pdf` directory. If the import file is called `W99`, then all files should be placed inside the `public/pdf/W/W99/` subdirectory.