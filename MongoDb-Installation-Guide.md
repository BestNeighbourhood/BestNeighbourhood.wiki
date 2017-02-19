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

## Connecting to Mongo using Robomongo (optional)

**Follow those instructions: **

https://onedrive.live.com/view.aspx?cid=b106ff393e1b30d9&id=documents&resid=B106FF393E1B30D9%21568&app=OneNote&authkey=!ABhrZNERDDI-cE0&&wd=target%28%2F%2FPRJ566.one%7Cee96c739-f2df-0848-bcf7-e4ef4c214f4a%2FMongoDb%7C717c9eec-a782-445a-a284-a63f7091d560%2F%29

