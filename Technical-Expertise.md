# Technical Expertise Required To Run the Anthology

In this section we give an overview of the technologies used in the ACL Anthology so that potential volunteers can see which skills are especially valuable for running the anthology. It is absolutely possible to contribute to the Anthology without being or becoming familiar with every or even any of these tools, but that will limit the ways in which a volunteer can help. For each tool we will try to give an impression of how much familiarity is required. It is of course absolutely possible for multiple volunteers to combine their expertise to cover the full range of tools used.

- Linux Servers: the anthology is designed to run on Linux servers (it may also be possible to run it on a non-Linux server, we never tried that) which means that a volunteer should have some basic knowledge of how to connect to a Linux server via, e.g., ssh and then do things such as creating files, managing user privileges or running and monitoring programs; all done via the shell.

- SQL / PostgreSQL: The Anthology stores data in a PostgreSQL database and every now and then some error during ingestion or a programming bug makes it necessary to make direct changes to this database. This means that it would be great if a volunteer had some knowledge of how to back up/reset a PostgreSQL database and how to inspect/manipulate entries in such a database.

- Solr: We use Solr for indexing and search in the Anthology. There are rarely any issues with this part of the systems once it has been set up, so experience with this tool is less important.

- Docker: In order to make managing of the Anthology easier, we created a Docker image for the Anthology. This can be used to run the Anthology within a specifically created environment - a container- where most of the work of setting up the Anthology will be done automatically. The Anthology can be used without any use of Docker, but it makes running the Anthology much easier and it is a key part of our plans for creating mirrors for the Anthology.

- Ruby/Ruby on Rails: The Anthology is implemented using the Ruby on Rails web application framework. It would be really good if we had volunteers with experience in using this framework, since most of the problems/bugs we have to deal with are due to the Ruby code. In the future it will also be necessary to update most of the code to work with never versions of Ruby and the other dependencies. New functionality for the Anthology will also rely primarily on adding Ruby code.

- Performance: there are several ways in which the Anthology can be optimised, and any knowledge in this area is a plus. Some possible paths forward could include better caching, a different web server, CDNs, and/or code changes. 