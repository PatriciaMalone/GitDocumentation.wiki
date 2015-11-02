##Starting a new feature/issue ##

 
###Netbeans###

[[images/NBBranch.png]]
 
###Visual Studio###

Inside Visual Studio Tortoise Git will help implement [GitFlow](GitFlow). If the Tortoise Git Extension is [installed](Installation) and the current project is under source control the TGIT menu items will become enabled.

[[images/StartFeature.png]]

Select 'Start new feature' this will prompt you to enter a Feature name (this will be the name of the branch so no spaces or special characters are allowed). 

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
PropertiesWnd.cpp and TMTest2.cpp, and added a new file mynotes.txt that I don't want to become part of the repository. The Solution explorer shows 2 red ticks indicating that these files have changed.  

[[/images/VSChanges.png]]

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
[[images/checkoutdev.png]]

Pull any changes on develop from GitHub to local repository

TGIT | Pull

pull origin/develop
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


Go to GitHub

Create pull request
[[images/CreatePullRequest.png]]

Assign reviewers via '@' tag in the comment fields and assign one reviewer via the 'Assignee' link on the RHS

[[images/OpenPullRequest.png]]

The Reviewers will received an email notification requesting a code review. 

The reviewers can either Pull the feature from GitHub or  can do the comparison on GitHub. 

The review can add comments on GitHub, if more code is required the developer may add more code, fix code locally, and commit again, and push again to GitHub.

Once the code review process is complete, the  feature can be merged into the develop branch on GitHub.

[[images/BeforeMergePullRequest.png]].

Add a commit message and confirm merge.

[[images/MergePullRequest.png]]












[Home](Home)