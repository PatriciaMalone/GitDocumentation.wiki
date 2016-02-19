##Starting a new feature / issue ##

###Process###
* Create feature banch off develop (or sub branch of develop)
* Make your code changes
* Review your changes 
* Commit to local repository
* Pull before you push (this should become your mantra)
* Merge any conflicts
* Push to origin
* Request code review, via a pull request 
* Merge your changes on origin via the pull request after code review  has finished
* Delete feature branch 


###Netbeans###

Create a new branch off dev using the menu option. Name the branch after an Issue that is assigned to you. Try to keep one issue per branch unless unavoidable.

[[images/NBBranch.png]]

[[images/NBCreateBranch.png]]

Make some changes and when ready to commit. Use the Team menu to 'Show Changes'. A list of changed/added files is displayed in an output tab. Note the grey '[Issue101]' marker a the head of the source tree that indicates the current branch. The blue markers in the source tree that indicate a file has changed in or below the marked tree. The grey '[-/A]' marker after the file name that indicates an added file. The grey '[-/M]' marker after the file name that indicates a modified file.

[[images/NBShowChanges.PNG]]

When ready to commit add a meaningful message.

[[images/NBCommitMessage.png]]

Prior to pushing feature to GitHub origin. Switch to dev branch. Pull origin/dev to get the latest changes.

[[images/NBPullOriginDev.png]]

Switch to feature branch and merge with dev

[[images/NBMergeDev.png]]

Push the feature branch to Origin\feature

[[images/NBPushMenu.png]]

[[images/NBPushSelect.png]]

Go to GitHub to do [Code review process](CodeReview)

###Visual Studio###

Inside Visual Studio Tortoise Git will help implement [GitFlow](GitFlow). If the Tortoise Git Extension is [installed](Installation) and the current project is under source control the TGIT menu items will become enabled.

[[images/StartFeature.png]]

Select 'Start new feature' this will prompt you to enter a Feature name (this will be the name of the branch so no spaces or special characters are allowed). 

This calls Tortoise git with the following git commands
    
	git checkout develop  
	git pull 
	git checkout -b feature/[featurename] develop


_**NB - The develop branch contains the code for the current release if you are developing code for a future release, then DO NOT use Start Feature you will need to create a feature branch off the branch for the future release.**_

The system is now ready to start developing the feature/issue as normal, changing files, adding files etc.


**Please Note, it is not advisable to use TGIT | Finish Feature as we are using GitHub, which handles the closing of a feature differently**

In the example below I’ve changed 2 files
PropertiesWnd.cpp and TMTest2.cpp, and added a new file mynotes.txt that I don't want to become part of the repository. The Solution explorer shows 2 red ticks indicating that these files have changed.  

[[images/VSChanges.png]]

To view the changes that that have been made for this feature can be viewed in 2 ways in Visual Studio.

1. Via the Team Explower tab, Home Button Changes link

[[images/VSChanges2.png]]

2. TGit | Show Changes

[[images/TGitChanges.png]]

TGit | Show Changes gives more information, double clicking on a modified file will indicate what changes have been made to the file. 

Its possible to add a file that is not under version control in this example mynotes.txt by right clicking and selecting ‘Add’.

It’s also possible to permanently remove this type of file for being considered for version control by right clicking and selecting ‘Add to ignore list’

When you are happy with the changes its time to commit changes to the **local repository**.

**Before committing changes it’s important to check we are on the correct branch.**

In the Team Explorer tab, on the Home | Branches tab check that the branch is your feature/issue branch.

[[images/Commit1.png]]

Now select TGit | Commit

[[images/Commit2.png]]

**Now do some local merging before pushing changes to GitHub**

checkout develop

[[images/CheckoutDev.png]]

Pull any changes on develop from GitHub to local repository

TGIT | Pull

[[images/PullDev.png]]

Checkout feature/[FeatureName]

[[images/Commit1.png]]

Merge develop (Merge develop into feature/[FeatureName]

TGIT | Merge

[[images/MergeDev.png]]

Any merge conflicts can be resolved at this stage.

[[images/MergeConflict.png]]

Push feature/[FeatureName] to origin

TGIT | Push ..

[[images/PushFeature.png]]


Go to GitHub to do [Code review process](CodeReview)

Once the feature branch has been merged into the develop branch on the origin (GitHub) and has been deleted it can be [deleted from your local repository](DeleteBranch).


 

[Home](Home)