# Release Process#

This is the procedure for creating a release

Once a point is reached that the develop branch is ready for release, the following process should be carried out.  
**Note: No further pull requests to origin/develop should occur until the release branch is created.**

###Process Summary###
* Checkout develop
* Pull from develop
* Create release branch -releaseno
* Make final changes - Update version number perhaps
* Commit changes to local release branch
* Push local release branch to GitHub
* Go to GitHub
* Merge release/releaseno into origin/master via pull request
* Merge release/releaseno into origin/develop via pull request
* Pull master to local build machine
* Do build and create install files from master
* Tag origin/master
* Delete release branch


## Netbeans##

Create a release branch locally based on the up to date dev branch. Note: a release branch must be made in both ePortal and API repositories.   
Name both 'release/v15.9.5' for example.

**Creation of the release branch is now complete.** Pull requests to origin/develop may resume.

Update version numbers in the release branch.

* **ePortal**: Update version numbers in **appversion.properties** in root, and **AppVersion.java** in the portalserv package. Commit the changes with an appropriate commit message.

* **API**: Update version number in **WebServicesProps.xml** in the conf directory under WEB-INF. Commit the changes with an appropriate commit message.

Push 'release/v15.9.5' branch to origin.

[Click Here for actions on GitHub](Release#on-github)

## Visual Studio ##

TGit | Start New Release

Enter release version

[[images/StartNewRelease2.png]]

e.g. v15.9.5

Which produces the following output:

[[images/StartNewReleaseResponse.png]]
  
The 'Start Release' calls the following git commands for you.

	git checkout develop

	git pull

	git checkout -b release/v15.9.5

**Creation of the release branch is now complete.** Pull requests to origin/develop may resume.

Now make the final changes for the release (Update version number)  
Make that final change. 

Build code  
Build install zips

Commit these changes using TGIT | Commit  
Push these changes to the origin. TGIT | Push

## On GitHub##

On GitHub we need to do the following

* merge release/v15.9.5 into origin/master
* merge release/v15.9.5 into origin/develop
* tag origin/master
* delete release branch

Go to GitHub, It should look like this:  
[[images/GHRelease.png]]

Open a Pull Request, to merge the release branch into origin/master by selecting 'Compare & pull request' button  
The pull request will open with the 'develop' branch as the base this needs to be changed to 'master'

base: master compare: release\v15.9.5

[[images/MergeReleaseToMaster.png]]

***

[[images/MergeReleaseToMaster2.png]]

***
Confirm Merge  

[[images/ConfirmMerge.png]]
***

**DO Not** Delete Branch

***

Open another Pull Request.  
base: development compare: release\v15.9.5

[[images/MergeReleaseToDevelop.png]]  

***

[[images/MergeReleaseToDevelop2.png]]  

***

[[images/MergeReleaseToDevelop3.png]]  

***

[[images/MergeReleaseToDevelop3.png]]  

***

Merge pull request  
Confirm Merge  
Delete Branch  

***

Select Release
[[images/GHReleaseSelect.png]]

Select 'Draft a new Release'
[[images/SelectDraft.png]]

Tag: V15.9.2 on **master** **- NB must be master**
[[images/TagRelease.png]]

Add a comment  
Publish Release  
Possibly add the list of issues included in this release

Add the zip files

Delete 'release/v15.9.5' branch on GitHub

[Delete the local branch](DeleteBranch)

[Home](Home)