##Cloning from GitHub##

GitHub provides a URL for each repository on the repositories Home page. It is usually located in the right hand side tool bar.

It is titled **HTTPS** clone URL. There is an option to copy it to the clipboard.

###GitHub Desktop###
* Click on the '+' on the top left of the interface.
*  Select the company enterprise GitHub to work from.
* Choose the clone tab.
* You will be presented with a list of repositories that you have been assigned collaborator role on.
* Select the repository you wish to clone.
* Choose where to locate the cloned repository.
* Click the 'Tick' to complete the cloning process.
 
###Netbeans###

* From within the Netbeans IDE, Select the Team-->Git-->Clone Menu option.

[[/images/NBClone.png]]

* Supply the repository URL.
* Enter your GitHub credentials.
* Choose where to clone the repository into. (Local directory)
* Tick the boxes to select which branches to clone. Click Next.
* Click Finish
* Netbeans will attempt to open the project automatically if you have chosen that option.

###GitGui###

* Start GitGui.
* Choose Clone Existing Repository.
* Enter the Repository URL to Source location field.
* Select where to clone the repository into. (Local directory)
* Click Clone.

###GitBash###
* Open a GitBash Command line box in the directory that you wish to clone the repository to. (Local directory)
* Type git clone &lt;url&gt;. Where &lt;url&gt; is the URL of the desired repository.


###Visual Studio###

Each repository in GitHub will have an edit box that will give you the URL from which you can clone the repository
[[/images/GitHubClone.png]]

You will need this URL to clone the repository.


In Visual Studio, on the Team Explorer tab

* click on the connect button (plug icon at the top), this will give you a list of available repositories, since we are starting we need to clone the repository. 
* Click the clone link, and enter the URL copied from GitHub to the yellow edit box, and enter the local directory where you want to clone the repository to, below this.
*  Once this is done click the Clone button. 

[[/images/VSClone.png]]
[Home](Home)