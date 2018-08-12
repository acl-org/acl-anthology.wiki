### List of venues shown on the index page
To edit the list of venues shown on the index page, open `app/controllers/home_controller.rb`. There is a list of acronyms that will be shown in the 2 pats of the index page: ACL venues and Non ACL venues. Currently, this list looks like this:
```
@acronyms_acl = ["CL", "TACL", "ACL", "EACL", "NAACL", "*SEMEVAL", "ANLP", "EMNLP", "WS"]
@acronyms_nonacl = ["COLING", "HLT", "IJCNLP", "LREC", "PACLIC", "ROCLING", "TINLAP", "ALTA", "RANLP", "JEP/TALN/RECITAL", "MUC", "TIPSTER"]
```
You just have to edit this and the changes will be shown after [clearing the cache](https://github.com/WING-NUS/acl/wiki/Small-notes#cache-expiry). There are also 2 lines of code (currently commented out) that can help you show all the available venues.

### Flash message on home page
Located at `app/views/home/_message.html`, the file is in pure html and just editing it is sufficient to change the message

### Cache expiry
Automatically runs when ingesting events. Can also be manually expired using this rake task:
```
$ rake cache:expire
```
Another option would be to restart the temporary memory by running this:
```
$ touch tmp/restart.txt
```
### Remote Solr server
To change the address of the Solr server to a remote one, change the address in `acl/config/solr.yml` for both production and development mode.

### Updating the popular pages
Run a variant of the following commands.
```
cat *log > access_log.txt
grep -vi bot access_log.txt | grep -vi spider | grep -vi slurp > sorted.txt

grep -vi \.bib sorted.txt | grep "GET /papers/" | cut --delimiter=\" -f2 | sort | uniq -c |sort -nr | head -100 > papers
grep "GET /people/" sorted.txt |  cut --delimiter=\" -f2 | sort | uniq -c |sort -nr | head -100 > people
```

### Creating the bib files for a venue

e.g.
```
rake export:all_volumes[U17-1]
for n in {000..016}; do rake export:all_papers[U17-1$n]; done
```
n.b. 000 should be 00 for workshops since their IDs are in the tens instead of hundreds.  Replace 016 with the actual last paper number.

Sometimes a double loop is helpful for creating the bibfiles for a venue.  This puts all of the variables in the front for multiple execution.
```
for y in 38; do for n in {00..17}; do rake export:all_papers["W18-$y$n"];done;done
```