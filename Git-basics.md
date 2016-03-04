# Cloning a project
In order to get all data from this repository on your machine, you firstly need to clone the repository. This is done only once, the first time you start the project, and your machine is going to recognize the folder that is being cloned as your local copy of the repository. You need to switch to the directory where you want the **ece368-warlight** folder to be added and then type the command:

`git clone https://github.com/yos233/ece368-warlight`

You need to enter information for your GitHub account, and the new folder should be added to your machine.

# Push/pull changes
There are two ways in which you want to interact with the GitHub repository of the project - uploading data to it (push) and downloading data from it (pull).

## Pull
Pull is the first command you need to run once you came back to write some code. It puts your local copy of the project up to date with what has been pushed to the GitHub repository. You need to go to your ece368-warlight folder and type the command:

`git pull`

##Push
Once you pulled, you are ready to write some code. After you changed some files, tested everything and you want to save the stage at which you are, you are ready to commit.
Firstly, you want to **add** files that you changed to your commit. That is done by typing following:

`git add name_of_the_file`

Note: you can add more files in the same line, just type names one after the other.
Once you added files, you want to make a **commit**. This is done by executing the command:

`git commit -m "your message"`

where your message is the short summary of what changes you have made. Please make them as descriptive as you can while keeping them one sentence long. After you commit, git saves the changes that you have made, but they are still kept at your machine. If you want to share your commit with the rest of us and upload it to the GitHub repository you execute the command:

`git push`

After you enter your GitHub account details, it will push your changes to GitHub. It is possible that someone else added some changes after you pulled last time, in which case git will not let you push. In that case, you need to pull again, and then push.
However, at this stage, you may get a **conflict**. Conflict is a situation where two teammates have been changing the same file. In that case, you need to go to the file where the conflict happened (git is going to tell you which file that is), find the conflict (it starts with the < signs, then a word "HEAD", and different changes are separated by = signs)
and manually resolve it. After you resolved it, make a new commit and try pushing again. 

# Branches
Branches are something like different versions of the project. We have a branch called **master**, which contains a fully functional project, and should not be updated that often (basically we update it only when we have a new release). A branch called **development** is used to put all of our codes together, and no one should be writing any new code while being on the **development** branch (unless it is some minor change for which you know that it is not going to break anything). Finally, there are our separate branches, that we work on, and which can be added/deleted as we go.

First of all, if you want to check the status of your current work, you type:

`git status`

This command shows you which branch you are on, as well as which files have been changed since your last commit. If you want to switch to another branch that already exists you type:

`git checkout name_of_the_branch`

Note:In order to switch branches, you need to have all of your changes either committed.

If you want to create a new branch you type:

`git checkout -b name_of_the_new_branch`

Once the new branch is created, it is created only on your machine, but in the GitHub repository. In order to push the branch to the repository, you execute the command:

`git push --set-upstream origin name_of_the_new_branch`

## Merging

Once you are satisfied with the changes you made, you want to merge the changes to **development** branch. 
First step is merging development to your branch. Firstly, check that you are on your branch, and type:

`git merge development`

If there are any conflicts, resolve them and push your changes.
After that, you change your branch to development and pull the changes that have been done to the branch in the meantime.

```
git checkout development
git pull
```

Finally, you merge your branch to development, make sure that there are no conflicts (there should not be any as you already resolved them on your branch), and push.

```
git merge name_of_your_branch    
git push
```

# Potentially useful commands

## Adding more files to your commit

If you made a commit, but you forgot to add something to it, you can do the following:
```
git commit -m 'initial commit'
git add forgotten_file
git commit --amend
```

## Throwing away not committed stuff
If after your last commit you messed up something and you want to go back to the stage of your last commit you execute the following command:
```
git reset --hard
```
Note: be careful with this one because the changes cannot be retrieved.

## Checking commits of the others
A command that is going to list you the commits that have been made on the branch that you are on is the following:
`git log`

It gives you a lot of information that can be used with some more complex git commands, which you can always google (such as commit id)