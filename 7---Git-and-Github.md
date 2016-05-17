## How to push your code to remote repository

Before you push your code to GitHub, please check if you have git installed on your machine. 

Open Terminal and type:

``` 
git --version
```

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
```

_Adds the files in the local repository and stages them for commit. To unstage a file, use 'git reset HEAD YOUR-FILE'_

**Step 5**
Commit the files that you've staged in your local repository.

```
git commit -m "First commit"
```

_Commits the tracked changes and prepares them to be pushed to a remote repository. To remove this commit and modify the file, use 'git reset --soft HEAD~1' and commit and add the file again_

**Step 6**
At the top of your GitHub repository's Quick Setup page, click  to copy the remote repository URL.

**Step 7**
In Terminal, add the URL for the remote repository where your local repository will be pushed.

```
git remote add origin remote repository URL
```

_Sets the new remote_

```
git remote -v
```

_Verifies the new remote URL_

**Step 8**
Push the changes in your local repository to GitHub.

```
git push origin master
```
_Pushes the changes in your local repository up to the remote repository you specified as the origin_