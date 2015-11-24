## Code Review Process##

_The following interactions are achieved in a browser viewing the project GitHub_

### Create a pull request##

Navigate to the development branch to initiate a pull request.

Click on the 'Compare & pull request button'.

[[images/CreatePullRequest.png]]

Assign one reviewer via the 'Assignee' link on the right hand side of the screen. Assign additional reviewers via '@' tag in the comment fields. If you type '@' in the comment field, a drop down list of contributors to the project is automatically presented. 

[[images/OpenPullRequest.png]]

The reviewers will received an email notification requesting a code review. 

For simple cases reviewers can do the comparison on GitHub. For more complex cases the reviewer will pull the feature from the branch on GitHub and use their local IDE to carry out the review . 

The reviewer can add comments on GitHub. All comments are notified to the developer automatically via email. If more work is required the developer can make changes, fix code locally, and commit to the local feature branch, and push again to GitHub. Reviewers comments should clearly indicate their assent / dissent to the merge being completed. Please make these comments as informative as possible.

A review is complete when all reviewers agree the code is ready to be merged. For C++ team this requires two reviewers, for ePortal it requires one reviewer.

When the code review process is complete, the  feature can be merged into the develop branch on GitHub.

[[images/BeforeMergePullRequest.png]].

Add a commit message and confirm merge.

[[images/MergePullRequest.png]]

Once this is done the feature branch is no longer needed and it can be deleted.

[[images/DeleteBranch.png]] 


[Home](Home)