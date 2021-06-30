# Bash scripts for MongoDB help

On the high side, the scripts are stored in /cybersecurity/bin/mongo/.
There is a README.txt file in the directory that provides a quick overview of the scripts.

Some of the scripts may be useful to developers, but are primarily of use to the System Administrators

Please see the README.txt file for specifics.


***

## Additionally, here are some useful commands.

### For restoring a DB:
`mongorestore --host=myHost --db=production --gzip --archive=/opt/share/dumpName.gz`
### For restoring a specific collection:
`mongorestore --host=myHost --db=production --collection user --gzip --archive=/opt/share/user-collection.gz --drop`

### For producing an export for entire DB:
`mongodump --db production --archive=production-archive --gzip`
### For producing an export for a specific collection:
`mongodump --db production --collection user --archive=user-archive --gzip`
### With older versions of mongo, eg(exempli gratia): 3.2, the following dump commands or more compatible.
* `mongodump --db=production`
* `mongorestore dump/`

***
### Some helper JS for Mongo:

```
var rgx = /user*/
db.getCollectionNames().forEach(function(name) {
    if(name.match(rgx)) {
        db.getCollection(name).drop();
    }
  });
```

`mongo < js.file |tee output.txt`


```
use staging;
var regx = /12\-12\-1*/;
db.getCollectionNames().forEach(function(name) {
        if (name.match(regx)) {
                print("Deleteing.. " + db.getCollection(name));
                db.getCollection(name).drop();
        }
});
```

```
db.getCollection('personnel-assigned').find({$where: function() {
        for (var key in this) {
            if (this[key] === "!") {
                return true;
            }
        }
        return false;
    }})1
```
