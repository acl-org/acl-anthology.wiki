We have also copied all the seeding functions into a rake task (`lib/tasks/xml_import.rake`) so they can be performed one by one without having to reset the whole database. Here are some instructions on how to use these tasks. Note: 

## Seed all volumes
This is an alternative to using the default seeding command `rake db:seed`. Please use this if you want to load the whole anthology database from local xml files (even though you can also use it to load from the anthology website). It would be best to drop and recreate the database if possible even though there are commands to truncate all tables. To do this use these commands (!!!WARNING: this will delete everything and will cause the anthology to stop working until you are done...):
```
$ rake db:drop
$ rake db:create
$ rake db:migrate
```
If any of these commands give an error, make sure you have stopped the Apache service: `sudo service httpd stop`

### Local seeding
First, put all the xml files in the `import` directory. Then you can run this command to seed all volumes:
```
$ rake import:xml[true]
```

### Online seeding
To load the xml files from the anthology and seed all volumes, run this command:
```
$ rake import:xml[true]
```
Beware that the the server must be fully functional and all xml files must be accessible for this to function correctly!

After the seeding of all volumes is complete, proceed to seeding the SIGs, Venues and Events.

## Seed a single volume
This is to help you seed only one xml of a volume. It is useful when a volume has been changed and you want to update it without having to reset everything. The data can be pulled both locally or directly from the anthology.

To load a local xml file, put in the `import` directory like this: `import/C92.xml`. Then you just need to add the anthology_id as an argument like this (beware that there is no space between true, the comma and C92):
```
$ rake import:xml[true,C92]
```
To load it from the anthology website (**this form does not work for local installs, use local seeding**):
```
$ rake import:xml[false,C92]
```
After you ingest a volume, all of the steps below must be run in order to link that volume correctly to Venues, Events, SIGs...

### Seed SIGs, Venues and Events
As stated above, each time a volume changes (or the database is recreated), you must relink the connections in the database. Each of these commands will issue a SQL query to truncate the respective tables and the mappings with volumes, then it will ingest them again.

To import the sigs, we have 2 ways: using the online yaml files from the anthology website or using local files stored in the `import` directory like this `import/sigann.yaml`. The 2 corresponding commands are as follows:
```
For online import (**deprecated, should be removed, depends on external connection**):
$ rake import:sigs 
For local import (**preferred version**):
$ rake import:sigs[true]
```
To import the venues and events use these commands. Keep in mind that the venues must always be run before the events. No internet connection is needed to run these commands. You can read more about them [here](https://github.com/WING-NUS/acl/wiki/Seeding:-Venues-and-Events).
```
$ rake import:venues
$ rake import:events
```

After running all of these commands the anthology database should be completed and running (not fully). Continue to index the data and do the exports to make it fully functional.