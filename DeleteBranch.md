## How to delete a branch##

### Netbeans##

Deleting a branch in Netbeans is simple. Finding out where you delete from is harder.

From the Menu bar, Team --> Repository --> Repository browser

[[/images/NBDeleteBranchMenu.png]]

You can not delete the active branch, indicated in the image below by the yellow diamond icon and the branch name in bold type. You may need to switch to a different branch before selecting a branch for deletion.

Select the correct branch in 'local', right click and select 'Delete branch'

[[/images/NBDeleteSelectedBranch.png]]

If you need to delete a remote branch [select the correct branch on GitHub](DeleteBranch#github). Some branches on GitHub may be protected, preventing deletion. (i.e. master and dev)

### Visual Studio###

Go back to the IDE and delete the local repository 'release/v15.9.5' branch

[[images/DeleteLocalReleaseBranch.png]]

To do this you need to be on the 'develop' branch
You also need to go a TGIT | Pull to get the changes that you have just made on GitHub. Otherwise the following error may occur.

[[images/DeleteBranchError.png]]

If you need to delete a remote branch [select the correct branch on GitHub](DeleteBranch#github). Some branches on GitHub may be protected, preventing deletion. (i.e. master and dev)

## GitHub ##

Select 'Branches'.

[[images/GH_DeleteBranch.png]]

Select the 'Bin' symbol for the branch.

[[images/GH_DeleteBranchSelect.png]]

Some branches on GitHub may be protected, preventing deletion. (i.e. master and dev) This is indicated above by the grey shield symbol.

[Home](Home)