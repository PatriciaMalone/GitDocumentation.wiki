##Starting a new feature/issue ##

 
###Netbeans###

[[images/NBBranch.png]]
 
###Visual Studio###

Inside Visual Studio Tortoise Git will help implement [GitFlow](GitFlow). If the Tortoise Git Extension is [installed](Installation) and the current project is under source control the TGIT menu items will become enabled.

[[images/StartFeature.png]]

Select 'Start new feature' this will prompt you to enter a Feature name (this will be the name of the branch so no spaces or weird characters are allowed). 

This calls Tortoise git with the following git commands
    
**git checkout develop ** 

Your branch is up-to-date with 'origin/develop'.
Already on 'develop'

**git pull **

Already up-to-date.

**git checkout -b feature/[featurename] develop**

Switched to a new branch 'feature/[featurename]'

The system is now ready to start developing the feature/issue as normal, changing files, adding files etc.

In the example below I’ve changed 2 files
PropertiesWnd.cpp and TMTest2.cpp. The Solution explorer shows 2 red ticks indicating that these files have changed.  

[[/images/VSChanges.png]]

[Home](Home)