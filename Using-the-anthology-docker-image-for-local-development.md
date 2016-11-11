It's much more convenient for ACL anthology contributors to do local development on their own machines instead of on a centralized server. However, the anthology app requires a lot of very specific dependencies to be installed before one can start local development on the ACL anthology web app. To get around this issue of everyone having to deal with these dependencies on their own, I have created a docker image that already contains all of the dependencies and contributors can jump right into development.

(**NOTE**: The following instructions have _only_ been tested on a MacBook Pro running macOS 10.12.1 since that's the only machine I have.)

### Prerequisites

1. Install [Docker for Mac] (https://www.docker.com/products/overview).
2. Make sure you have set up your development machine such that you can check out the ACL anthology code on your development machine without using a password, i.e., you have the ssh keys properly set up. Refer to [this document](https://help.github.com/articles/generating-an-ssh-key/) for more details.

### Steps
1. Download and run the pre-compiled docker image using the following command **BUT** replace `<USER>` and `<EMAIL>` with your full username and email address you usually use for GitHub (e.g., "Nitin Madnani" and "nmadnani@foobar.xyz"). This name and email is what's going to show up in the git commit log.

 ```bash
docker run --rm -e GITUSER='<USER>' -e GITEMAIL='<EMAIL>' \
-v ~/.ssh/id_rsa:/home/acluser/.ssh/id_rsa \
-v ~/.ssh/known_hosts:/home/acluser/.ssh/known_hosts \
-p 3000:3000 -it aclanthology/webapp /bin/bash -l
 ```

 What this command does is passes in your git username and email as environment variables to the docker container. It also mounts your `~/.ssh/id_rsa` and `/.ssh/known_hosts` file into the container for easier code checkout (next step). It also binds port 3000 inside the container to port 3000 on the host machine. 

 **IMPORTANT**: If you do not set `GITUSER` and `GITEMAIL` properly in the above command, any commits and pull requests you make will be corrupted.

2. Running the previous command will drop you into a shell in the container as a user called `acluser` with the current directory set to that user's home directory (`/home/acluser`). The only file you will in the current directory is a file called `setup.sh`. Run it:

 ```bash
acluser@ce1479e519c1:~$ ./setup.sh
 ```

 This command: 
  - starts the database server
  - clones the anthology webapp repository to the `anthology` subdirectory under `/home/acluser`
  - tells git your name and email
  - installs all of the dependencies

3. At this point, you have a working anthology web app installation. To launch the web app, [seed the database](https://github.com/WING-NUS/acl/wiki/Seeding-1:-Initial-database-seeding) using the XML files that are already in the repository and run the app as follows:

 ```bash
 cd anthology
 rake db:create
 rake db:migrate
 rake import:xml[true]
 rake import:sigs[true]
 rake import:venues
 rake import:events
 rails s
 ```
 
 Note that the `import:xml` command is probably going to take about 20-30 minutes.

4. Now go to `http://localhost:3000` in your browser and you should see the ACL anthology web app running. **NOTE**: the links to PDFs and bib files etc. will not work since they are not on your local machine. Min-Yen says he is working on addressing that. Note also search will not work since it requires Apache Solr 3.5 - which is too old and does not work inside the docker container properly.

5. Hit Ctrl-C to quit the app, make changes to the source code (using `emacs` or `vim` installed inside the container), and re-run `rails s` to see the changes reflected in the web app.

6. You can create branches and push code from inside the container as you would normally do.

### Technical Notes
 
1. Another (possibly preferable) way to do development would be to check out the git repository outside the docker container and simply mount it inside the container as part of the `docker run` command. However, this is extremely slow due to the way the filesystem mounting currently works in Docker for Mac. See [this thread](https://forums.docker.com/t/file-access-in-mounted-volumes-extremely-slow-cpu-bound/8076/1) for more details.

2. You might find that Docker takes up a lot of free space as you continue to use it. This can be problematic on Mac laptops with smaller SSDs. To reclaim your space, you can click on the Docker icon in the menubar, go to Preferences -> Uninstall/Reset and then click on "Reset to factory defaults". 