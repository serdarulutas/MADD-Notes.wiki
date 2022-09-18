# Important

* Use `git status` to see the project status
* Use `git branch` to see which brances exists, and which branch you are on. 

***

# Create a git repo

When on  the project folder, call the command below. This will create a repo on the working directory, 

`git init`


***

# Add files to git repo

`git add <filename>` , or

`git add -A` for all files


***

# Exclude files from git repo

Create a hidden `.gitignore` file under the root directory and list all the files' relative paths. git will ignore each file listed in the .gitignore file


***

# Commit changes to the repo directory

Call `git commit -m "<custom text message` . 
This will keep local repo up to date. But it will not push the changes to the remote repo for you. 


***

# Assign a remote repo to the local git file

This is how git knows where eventually to upload the file. 

`git remote add origin <git_repo_url>`

call `git remote -v` command to verify the result. 