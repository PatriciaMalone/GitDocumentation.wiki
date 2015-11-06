## Reverting a file or files to the state in a previous commit.##

Sometimes it is necessary to revert a file or files to the state that they were in in a specific commit.

### Netbeans###

Select a file, right click to see Git history. A Screen with the commits that the file appears in is presented.

[[images/NBGitShowHistory.png]]

Select the version of the file you wish to retrieve.

[[images/NBSelectFromHistory.png]]

Right click on the selected file history, Choose revert file. The file will be immediately tagged as modified ready for further modification or committing.

[[images/NBRightClickHistory.png]]

You can choose to revert all or part of the committed changes by selecting multiple files.

The reverted files status will be set to modified.

Commit the changes and push to origin to complete the task.

### Visual Studio ###

TGIT | Show log

Select from the list the commit you wish to revert

Right click

Select 'Revert change by this commit' 

[[images/VSRevertCommit.png]]

The changes need to be recommited 



[Home](Home)
