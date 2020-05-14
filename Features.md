  * [All Application Usage](https://github.com/TheBotBox/AppsUsageMonitorAPI/wiki/All-Application-Usage)     
To show the list of usage stats of all the applications used for the time duration requested within API.
  * [Query for a package](https://github.com/TheBotBox/AppsUsageMonitorAPI/wiki/Query-for-a-package)   
To show the usage stats of a specific package for which request has been made in the API.
  * [App Timeline](https://github.com/TheBotBox/AppsUsageMonitorAPI/wiki/App-Timeline)   
To show the complete timeline of a specific package requested. This will return a `List` of `List` of type [`TimeLine`](https://github.com/TheBotBox/AppsUsageMonitorAPI/blob/master/appusagemonitor/src/main/java/bot/box/appusage/model/TimeLine.java) from which we can retrieve the open and exit timestamps of the package requested as shown in [`TimeLineAdapter`](https://github.com/TheBotBox/AppsUsageMonitorAPI/blob/master/app/src/main/java/com/example/appusage/adapter/AppTimeLineAdapter.java)   
`List<List<TimeLine>>` returns the total number of time, specific package has been opened and closed
![-feature-graphic](https://user-images.githubusercontent.com/41512314/81976693-903cc400-9646-11ea-8b39-11fdbc6e4266.PNG)  
The internal list is of fixed size `3`. Fetching index `0` will return the start time, similarly index `1` will return the exit time.    
For further details, refer to the sample [app](https://github.com/TheBotBox/AppsUsageMonitorAPI/tree/master/app)

  

