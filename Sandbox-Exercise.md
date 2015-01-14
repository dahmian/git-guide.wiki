This is a exercise for people who have not used git before. This guide walks you through setting up a git repository from scratch, and how to add a file to version control. This guide assumes you already have git installed.

First, let's create a new git repository on your local machine by entering the following commands into your command line:
##### 1. Set up

    cd ~/
    mkdir git-sandbox
    cd git-sandbox
    git init

Git init sets up a folder called .git that contains all the information git needs to run a repository. You probably won't need to modify the .git folder, it's just needed to run a repo.

##### 2. Status
Now that we have a repo set up, we want to learn more about it. Git status can tell us what our current state is and it very often tells you commands relevant to your current situation. Let's try it out right now, enter the following into your command line:

    git status

Git should tell you that your on a branch called "master", and that there is nothing to commit. You should also note that git status very helpfully gives you some instruction on how to add a file.

##### 3. Create file
Create a new file, and run git status to see how things changed:

    touch test.txt
    git status

Git status tells us that we have an untracked file. This just means we created a file, but we didn't put it into version control. Being the great command that it is, git status even tells us the command that we need to add files to version control.

##### 4. Add File
Git add marks a file to be included into a commit:

    git add test.txt
    git status

This time, git status tells us that we have marked a file for a commit, but we haven't finished the commit. Git status does give us some instruction here, but it's not relevant right now. Instead, let's finish the commit.
##### 5. Commit

    git commit -v

Git's ready to commit the change, but it needs some information from us. Git needs a text description of the commit. To accomplish this, git opens up a text editor. Just write a message and write it to disk to make the commit. After that, let's run git status again.

    git status

This time, git tells us that we don't have anything left to commit. Git provides another command that let's us look at our commit history:

    git log

This shows us that we have made one commit, the author, the date and the commit description. Git also has a 40 character unique identifier for the commit.

##### 6. Modify
Now that we have a file under version control, let's try making a change and seeing what happens:

    pwd > test.txt
    git status

Git status tells us that we modified the test.txt file but git is not tracking the change. We need to add the file and commit the change, just like before

    git add test.txt
    git commit -v

Take a close look at the window after running commit -v. Notice that it lists out the files that are in the commit, and gives us a diff of the change. It's a good practice to use the -v flag to double check your work.