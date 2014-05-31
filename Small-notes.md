### Flash message on home page
Located at `app/views/home/_message.html`, the file is in pure html and just editing it is sufficient to change the message

###Cache expiry
Automatically runs when ingesting events. Can also be manually expired using this rake task:
```
rake cache:expire
```

###Remote Solr server
Change the address in `acl/config/solr.yml`
