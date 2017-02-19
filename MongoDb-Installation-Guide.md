# How to Install MongoDb on Ubuntu 16.04 

This document covers steps to set up mongoDb on your local machine (for the project)

**Follow those instructions :**
https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-16-04 

**execute mongodb in shell :**
     
   `mongo `

**then create database :**
    
`use neighbourhood`

**add one test doc** 
         
`db.dbInfo.insert({"name" : "Neighbourhood"})` 

**(now our db is in the list )** 
    
`show dbs`
              
**to create super user :** 

`  use admin`

  `db.createUser ({ user : "maxmongo" , pwd: "ttc_average", roles : [{role: "readWrite", db : "Neighbourhood"},"clusterAdmin"]}) `


