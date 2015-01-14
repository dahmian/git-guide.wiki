This is a exercise for people who have not used git before. This guide walks you through setting up a git repository from scratch, and how to add a file to version control.

First, let's create a new git repository on your local machine
##### 1. Set up

    cd ~/
    mkdir git-sandbox
    cd git-sandbox
    git init

##### 2. Status
Git status is a great command, it gives you a status update and it very often tells you commands relevant to your current situation. Let's try it out right now.

    git status

Git should tell you that your on a branch called "master", and that there is nothing to commit. It also gives you some useful instructions on how to proceed.

##### 3. Create file
Let's create a new file and then run git status again.

    touch test.txt
    git status

Git status tells us that we have an untracked file. This just means we created a file, but we didn't put it into version control. Being the great command that it is, git status even tells us the command that we need to add files to version control.

##### 4. Add File

    git add test.txt
    git status

This time, git status tells us that we have marked a file for a commit, but we haven't finished the commit. Git status does give us some instruction here, but it's telling us how to undo the add. Instead, let's finish the commit:
##### 5. Commit

    git commit -v

Git's ready to commit the change, but it needs some information from us. Git needs a text description of the commit. To accomplish this, git opens up a text editor. Just write a message and write it to disk to make the commit. After that, let's run git status again.

    git status

This time, git tells us that we don't have anything left to commit.

##### 6. Modify
Now that we have a file under version control, let's try making a change and seeing what happens.

    pwd > test.txt
    git status

Git status tells us that we modified the test.txt file. While we have modified the file, git is not yet tracking the change. To get the change tracked we need to add the file and commit the change, just like before

    git add test.txt
    git commit -v

Take a close look at the window after running commit -v. Notice that it lists out the files that are in the commit, and gives us a diff of the change.