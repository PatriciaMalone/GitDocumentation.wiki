# How to resolve binary conflicts#

What happens when you try to merge a modified binary file (Image, .dll etc.) into a branch that also contains a modified version of the file?

A conflict is inevitable. Which file is the correct one? Git does not know. You have to tell it.

## There are two options:##

_**The following solutions are from the article linked to below.**_

### Resolve using mine###

The file in your working copy is still the copy from your current branch – in other words, it was not modified by the merge attempt. To resolve the conflict and keep this file:

`git add somefile.dll `  
`git commit –m “My commit message for the merge”`

### Resolve using theirs###

If you prefer to resolve the conflict using their copy, you need to get the version of the file from the branch you were trying to merge in:

`git checkout otherbranch somefile.dll`

Now that you have the correct version of the file in your working copy, you can mark it as resolved (by adding it), and commit:

`git add somefile.dll`  
`git commit –m “My commit message for the merge”`

**Note** that in place of otherbranch, you can use any name that refers to a branch:  
            a local branch name (otherbranch), a remote branch name (origin/master), a specific commit SHA (980e3cc), etc.

For example, if you were merging in from your remote when you received the conflict, and you wanted to resolve using the remote version, you would retrieve that copy of the file using:

`git checkout origin/master somefile.dll`

You then add the file and commit as described above.

**UPDATE:** There is a short cut for getting the copy from the other branch:

`git checkout --theirs -- somefile.dll`


***


[Link to article describing solution to binary conflicts](https://lostechies.com/joshuaflanagan/2010/01/29/how-to-resolve-a-binary-file-conflict-with-git/ )

[HOME](Home)