Here we will go through a quick guide on how to work with the Solr/Jetty instance on the server. 

# Introduction
*(As noted in the README, the search functionality in the Anthology depends on an external package called Solr.  Currently (2016 Oct), the version of Solr that is used in the production version is 3.5.  Make sure to install an appropriate version that works with the current production Rails code)*  

Jetty is a [Java servlet](http://en.wikipedia.org/wiki/Java_Servlet) and is an independent instance from our anthology app. It can run without the app running and can be deployed to a different server. [Solr](http://en.wikipedia.org/wiki/Solr) is a search platform running on Jetty. It is using the Lucine search library written in Java. Solr can have multiple cores, but as of writing we only have one: the Blacklight core. 

This combo is responsible for all search functionality, from fetching data from database, indexing it to running search queries and returning results. So if at any time you need to change the search behavior, you will need to read this guide and the other guide on Blacklight.

# Basics
Both Jetty and Solr are located in `/var/opt/`. Basically you wouldn't need to touch the jetty folder as everything is setup to work. When changing solr code in the anthology, just go to the `var/www/acl` folder in the antho home directory, use `git pull` and copy `jetty/solr` to `/var/opt/solr`. Then you can index some data using this command:
```
$ rake acl:reindex_solr
```
