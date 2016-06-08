<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [How to push your code to remote repository](#how-to-push-your-code-to-remote-repository)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## How to push your code to remote repository

Before you push your code to GitHub, please check if you have git installed on your machine. 

Open Terminal and type:

``` 
git --version
```
If you still do not have it, please find [Git installation here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

**Step 1** 
* [Create a new repository on GitHub.](https://help.github.com/articles/creating-a-new-repository/) 
_To avoid errors, do not initialize the new repository with README, license, or gitignore files. You can add these files after your project has been pushed to GitHub._

**Step 2**
* Open Terminal. Navigate to working directory on your local machine.

**Step 3**
* Initialize the local directory as a Git repository.

```
git init
```

**Step 4**
* Add the files in your new local repository. This stages them for the first commit.

```
git add .
#Adds the files in the local repository and stages them for commit. To unstage a file, use 'git reset HEAD YOUR-FILE'

```
**Step 5**
* Commit the files that you've staged in your local repository.

```
git commit -m "First commit"
#Commits the tracked changes and prepares them to be pushed to a remote repository. 
```
**Step 6**
* At the top of your GitHub repository's Quick Setup page, click  to copy the remote repository URL.

**Step 7**
* In Terminal, [add the URL for the remote repository](https://help.github.com/articles/creating-a-new-repository/) where your local repository will be pushed.

```
git remote add origin remote repository URL
#Sets the new remote
```

```
git remote -v
#Verifies the new remote URL
```

**Step 8**
* [Push the changes](https://help.github.com/articles/pushing-to-a-remote/) in your local repository to GitHub.

```
git push origin master
#Pushes the changes in your local repository up to the remote repository you specified as the origin
```