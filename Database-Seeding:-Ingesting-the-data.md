# Database seeding
As this is one of the core features of the Rails app for the ACL anthology, we have an obligation to describe in detail how we came to design the process and give some explanation of the code. These instructions are intended to help you understand the seeding process quickly so you are taking over the coding, you will be able to start in no time.

## Motivation
So why do we need to seed (or ingest) the data? Well firstly, there are currently more than 29.000 papers in the ACL Anthology, and we really don't want to import this data in the database by hand, do we? This is why the current method of storage are structured xml files. They have ALL the information that is needed to build the whole anthology from scratch. All of it, without any lost of information. This allows for easy porting if later on ACL decides to move to another platform or database or a new website.

## Process
The process of seeding data is described quite detailed in the README installation file. If you are going to work with the seeding process a lot, one thing you have to note is that you will need to reset the database each time there is a change to the schema, and is good to reset it in seeding too (though not necessary). The basic steps for resetting are:
```
rake db:drop
rake db:create
rake db:migrate
rake db:seed
```

## Database schema
To understand what I am talking about, first you will need to know what the ACL is and what it's schema is. There is a description and a basic schema in this paper: [Integrating User-Generated Content in the ACL Anthology](http://aclweb.org/anthology//W/W12/W12-3209.pdf)

Of course the current schema is much more complicated and could be found in `db/schema.rb`. Have a look and try to understand how things are connected before diving in.

## Overview
All seeding of data is done inside the `db/seeds.rb` file. Why is it there and not in lib as a rake task? Because this is the standard Rails way and this is the only reason there is such a file there :) 
The seeding process will seed in the following order (can be changed soon):
```
1. Delete old data (does not delete everything so be careful!)
2. Seed the Volumes one by one (and all the papers in them)
3. Seed the Venues and their Events
4. Seed the SIGs
```
We are using the [REXML](http://www.germane-software.com/software/rexml/docs/tutorial.html) external library that will help us in parsing the xml file and save us some coding time. We will go into detail how it works later on.

## Seeding Volumes
It starts at almost the end of the file. We have a set of code and years of the current anthology. You can add any other that come in later years. 
```
codes = ['D', 'E', 'W'] # This is an example
years = ('00'..'13').to_a + ('65'..'99').to_a
```
Then we send an HTTP request to the anthology server and of it is HTTPOK, that means there is an anthology there and we will seed it using the `load_volume_xml` function.

I think the code itself is self explanatory, so I will just go over some details of REXML. First, to get a lower level tag we use `parent.elements['child']`. To get the tag content, use `parent.elements['child'].text`. We can also get the tag attributes by using `doc.attributes['id']`. A good practice is to always check if a tag exists before accessing it in any way:
```
@paper.address = p.elements['address'].text      if p.elements['address']
```
Along with the volume, we are also saving a front matter, which we consider a more special paper. This is for convenience in later indexing.

## Seeding Venues and Events
Venue is where an event took place, so Events are basically Venues with a year. The Event model is completely internal and as no meaning to the end user (as they can always select a Venue and a year which will yield an equivalent of a Event).

The seeding itself is completely by hand as we are not provided with any files or whatsoever.
```
Venue.create(acronym: 'ACL', name: 'ACL Annual Meeting', venueid: 'ACL')
Event.create(venue_id: @acl.id, year: '2013', kind: 'conference')
```

## Seeding SIGs
The method is the same as Volumes, we have a list of SIGs and we check if there is a response from the acl server. If there is, we just use `load_sigs` to extract the SIGs and their relation to the Volumes. Here as of writing, ACL is using the yaml structure to store SIGs. The code is short and self explanatory.

## Seeding individual volumes
We also have copied all the seeding functions into a rake task so they can be performed one by one without having to reset the whole database. Here are some instructions on how to use these tasks.
### Ingest single volume
This is to help you seed only one xml volume. It is useful when a volume has been changed and you want to update it. The data can be pulled both locally or directly from the anthology. 
To load a local xml file, put in the `local` directory like this: `local/C92.xml`. Then you can run this command (beware that there is no space between C92, the comma and true):
```
$ rake import:xml[C92,true]
```
To load it from the anthology website, you can just run any of the 2 commands:
```
$ rake import:xml[C92,false]
$ rake import:xml[C92]
```
After you ingest a volume, all of the steps below must be run in order to link that volume correctly to Venues, Events, SIGs...
### Relink and recreate SIG, Venue and Event to Volume mappings
As stated above, each time a volume changes, you must relink the connections in the database. Each of these commands will issue a SQL query to truncate the respective tables and the mappings with volumes, then it will ingest them again.

```
$ rake import:sigs
$ rake import:venues
$ rake import:events
```
Keep in mind that the venues must always be run before the events.
## Conclusion
Although there are constant checks for validation, the seeding process can sometimes get an error and stop. We haven't made any exception catching since we are in full control of the input and process and we think it is much better to crash loudly so we know that there is some problem in the anthology. Overall, we do hope that you find this guide useful and get things running fast in later iterations. We really tried to comment a lot :)

