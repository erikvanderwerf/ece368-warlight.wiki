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
However, at this stage, you may get a **conflict**. Conflict is a situation where two teammates have been changing the same file. In that case, you need to go to the file where the conflict happened (git is going to tell you which file that is), find the conflict which is going to look something like following

`"<<<<<<< HEAD:file.txt
Hello world
=======
Goodbye
>>>>>>> 77976da35a11db4580b80ae27e8d65caf5208086:file.txt"`

and manually resolve the conflict. After you resolved it, make a new commit and try pushing again. 