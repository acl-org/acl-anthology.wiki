# Seeding Venues
The venues are stored in the `db/venues.txt` file. Here is a sample:
```
"CL" 		=> "Computational Linguistics Journal:ACL",
"TACL" 		=> "Transactions of the Association of the Computational Linguistics:ACL",
"ACL" 		=> "ACL Annual Meeting:ACL",
```
As you can see, the format is "ACRONYM" => "This is the name of the Venue:venue_type". The colon is chosen as it is quite unique but can be changed at any time. You will just need to change it in the text file and in these 2 files: `db/seeds.rb` and `lib/tasks/xml_import.rake`

The acronym must be unique. venue_type is usually 'ACL' or 'Non ACL' but if there are new types you can just change venue_type to anything you want.

When you are done, use one of the 2 methods [Seeding 1](https://github.com/zamakkat/acl/wiki/Seeding-1:-Initial-database-seeding) or [Seeding 2](https://github.com/zamakkat/acl/wiki/Seeding-2:-Individual-elements) to apply the changes. As of writing method 2 is preferred as it is safer (no need to delete the database):
```
$ rake import:venues
```
To show the venue in the home page, open the `app/controllers/home_controller.rb` and find these lines:
```
@acronyms_acl = ["CL", "TACL", "ACL", "EACL", "NAACL", "SEMEVAL", "ANLP", "EMNLP", "WS"]
@acronyms_nonacl = ["COLING", "HLT", "IJCNLP", "LREC", "PACLIC", "ROCLING", "TINLAP", "ALTA", "RANLP", 
  	"JEP/TALN/RECITAL", "MUC", "TIPSTER"]
```
These correspond to the 2 tables on the index page. Add the acronym of the new Venue accordingly.

# Seeding Events
AFTER the Venues are finished seeding, we can seed the events. There are a 3 levels of adding different volumes to events.

## Default Events
The default events are hard-coded in the scripts. If in the unlikely event that this needs to be changed, please do so by changing the code in `lib/tasks/xml_import.rake` and `db/seeds.rb`.It is currently like this (snippet): 
```
'A' => "ANLP", # ACL events
'C' => "COLING", # Non-ACL events
'D' => "EMNLP", # ACL events
'E' => "EACL", # ACL events
```

## Joint Events
For the joint events, we use a hash mapping (`db/joint_map.txt`) to show that the events is a joint one. The map is built on top of the default events mapping, i.e. we only need to specify the extra venues that the meeting took place at. E.g. P84-1 is a joint meeting of ACL and COLING, but by default all P volumes are mapped to ACL so we don't need to specify it in both ACL and COLING, just COLING is enough. 

Here is how the map looks like:
```
"A00-1" => "NAACL",
"A00-2" => "NAACL",
"A00-3" => "NAACL",
"A00-4" => "NAACL",

"H05-1" => "EMNLP",
"H05-2" => "EMNLP",
```
As you can see, the mapping is just `"volume anthology_id" => "VENUE_ACRONYM1 VENUE_ACRONYM2"`. If there is more than one joint venue (a joint meeting of 3 venues or more) then separate them with spaces: `"A00-1" => "NAACL ACL ANLP"`. 

You should also note the if an anthology has multiple volumes, you will need to add them one by one, e.g. A00 has 4 volumes so you have to write 4 entries for A00-1, A00-2, A00-3, A00-4. This is for better performance and handling the case of volumes in a given anthology belonging to different venues, e.g. A00-1 belongs to NAACL but A00-2 does not... (This happens a lot in the workshops).

(Examples are given for easier understanding and are not necessarily correct.)

## Workshop Events
Just like the Joint events, we use a hash map `db/ws_map.txt` to map all the workshops. Here is a sample:
```
"W12-09" => "WS",
"W12-10" => "WS",
"W12-11" => "JEP/TALN/RECITAL",
"W12-12" => "JEP/TALN/RECITAL",
"W12-13" => "JEP/TALN/RECITAL",
"W12-14" => "JEP/TALN/RECITAL",
"W12-15" => "WS",
"W12-16" => "WS",
"W12-17" => "WS",
"W12-18" => "NAACL HLT",
"W12-19" => "NAACL HLT",
```
The format is the same as the joint events one.

After all the changes are made, again you can use any of the 2 methods, the second one is:
```
$ rake import:events
```