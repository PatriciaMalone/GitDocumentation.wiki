##Hotfix process##

The process for a hotfix is as follows

* branch off master

* merge back into develop(or release branch if its active) and master

(Note you can only hotfix the last released version)

### Visual Studio ###

TGit | Start Hotfix

[[images/StartNewHotfix.png]]

[[images/StartNewHotfixResponse.png]]

Make changes for the hotfix, and update you version file number.

Commit changes TGit | Commit

Push the hot fix branch TGit | Push

Go to Git Hub


##On GitHub##
Create Pull Request

[[images/PullRequestHotFix.png]]

Open the pull request --*** **make sure the base is master**

[[images/PullRequestHotFix2.png]]

Add your assignees, and code reviewers.

Do the [code review](codeReview) process 

Once the code review is done, merge your pull request into master.

**DO NOT delete** the hotfix branch at this satge as you also need to merge the hotfix into the develop (or release) branch

You will also need to merge the  hotfix into develop (or release branch)

Do this via a pull request.

Once this is done you can delete the hotfix branch

And you can also delete the branch locally (once you are not in that branch).
 

[Home](Home)