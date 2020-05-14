# Fetch Usage for a specific package  
To query the usage details for any specific package is as simple as it can get.
```
Monitor.scan().queryFor(this).whichPackage("package.to.query")
           .fetchFor(Duration.TODAY);
``` 
