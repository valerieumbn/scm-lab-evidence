Q1. Why is a commit history useful when maintaining software? Give one concrete maintenance situation (for example finding when a bug appeared) and refer to your own commits.

* It is useful because it allows developers to track changes made to a project over time. It also help developers to identify problem and understand the changes that been made. For example, if an error occurs in the README file, I can check the commit history and identify which commit modified the file.





Q2. Explain the difference between Git and GitHub, using your two repositories (the exercise repository and scm-lab-evidence) as examples.

* In this practical activity, I used Fit to manage my local scm-lab-evidence repository and then uploaded it to GitHub. I also used the GitHub Skills exercise repository to practise creating branch and submit a pull request. Therefore, Git manages version control while GitHub provides an online platform for collaboration and repository hosting.





Q3. In the GitHub Skills exercise you worked on a branch and used a pull request instead of changing main directly. What risk does this reduce?

* It reduce the risk of incomplete or incorrect changes directly into the main branch. A pull request allows other to review the changes before they are merged which helpful to identify possible errors and prevents changes from affecting the main project.





Q4. State which of your commands changed only your computer and which 

changed GitHub.

* git init, git add, git commit, git switch, git merge and git restore change or manage files and Git history on my local computer.
* git clone command downloaded a copy of the repository from GitHub to my computer.
* git push command uploaded my local commits to GitHub and git pull download and integrate changes from GitHub into local repository.



Concept Table



Repository- A project folder that contains files and the complete Git history.

Working Tree- The files and folders that you can view and edit on your computer.

Staging Area- A place where selected changes are prepared before being committed.

Commit- A saved snapshot of changes in the repository, together with a message.

Branch-A separate line of development that allows changes to be made without directly affecting another branch.

Merge- The process of combining changes from one branch into another branch.

Remote- A version of a repository stored on another server, such as GitHub.

Push- Uploading local commits to a remote repository.

Pull- Downloading and integrating changes from a remote repository into the local repository.

Clone- Creating a local copy of a remote repository.

