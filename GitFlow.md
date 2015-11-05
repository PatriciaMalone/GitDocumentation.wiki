# GitFlow Branching model #
We will be using the GitFlow workflow, the basics of which can be found here

 [http://nvie.com/posts/a-successful-git-branching-model/](http://nvie.com/posts/a-successful-git-branching-model/ "GitFlow")

Gitflow is a process that allows Software Development Teams to produce high quality output in a distributed environment.

To implement Gitflow the repository has a structure imposed on it. The repository is created and two major branches are created, Master and Dev (Development).

Essentially all software releases are built from code in the master branch. Almost all active development is carried out in the dev branch.

We will implement a process involving [feature branches](DoFeature). Feature branches will (Normally) contain a coding solution for a single issue. The feature branch will be named after the issue number for clarity. Feature branches are derived from the dev branch. Feature branches keep work isolated from the main dev branch reducing the risk of breaking builds. Before a feature branch is integrated into dev a [code review](CodeReview) process is completed.

From time to time the dev branch is merged into the master branch prior to a release via a release branch. The release process is documented [here.](Release)

[Home](Home)