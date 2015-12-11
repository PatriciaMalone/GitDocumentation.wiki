## Reverting the latest Commit##

On occasion it is necessary to revert the last commit. For the purposes of definition the last commit is literally that. No additional commits have been added to the system prior to attempting this solution. (Immediate, prior to any other commits in the active branch, it is effectively an "Undo"). Git will attempt to read the previous commit and re-commit it on top of the last commit.

Git allows reverting the last commit in the following ways:

### Netbeans###

[[images/NBGitRevertCommit.png]]

Choose which branch the commit should be reverted from. This adds a new commit to the history.

[[images/NBGitRevertCommit2.png]]


### Visual Studio ###

TGIT | Show log

Select from the list the commit you wish to revert

Right click

Select 'Revert change by this commit' 

[[images/VSRevertCommit.png]]

The changes need to be recommitted

[[images/VSRevertCommit2.png]]


[Home](Home)