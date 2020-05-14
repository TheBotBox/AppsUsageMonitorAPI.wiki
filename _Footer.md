**1.** [<strike>Duration</strike>](https://github.com/TheBotBox/AppsUsageMonitorAPI/blob/master/appusagemonitor/src/main/java/bot/box/appusage/utils/Duration.java) is deprecated. Instead, use [DurationRange](https://github.com/TheBotBox/AppsUsageMonitorAPI/blob/master/appusagemonitor/src/main/java/bot/box/appusage/utils/DurationRange.java)   

**2.** [v2.0.1](https://bintray.com/boxbotbarry/maven/appusagemonitor/2.0.1) onwards, 
```
    @Override
    public void showProgress() { }

    @Override
    public void hideProgress() { }

```
are completely optional to override 