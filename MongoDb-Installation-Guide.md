 # How to Install MongoDb on Ubuntu 16.04 
 
**Follow those instructions : **
https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-16-04 

**To execute mongodb in shell : **
     `mongo `
**then create database : **
    ` use neighbourhood `
 Add one test doc                    >_  db.dbInfo.insert({"name" : "Neighbourhood"}) 
 (now our db is in the list )    >_  show dbs              
 To create super user :   
  >_  use user 
  >_  db.createUser ({ user : "maxmongo" , pwd: "ttc_average", roles : [{role: "readWrite", db : "Neighbourhood"}, "clusterAdmin"]}) 