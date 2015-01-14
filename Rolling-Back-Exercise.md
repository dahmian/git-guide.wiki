For this exercise, you should already know how to add and commit files to a repo. You should also have a repo set up with two commits. If you don't feel free to follow the [sandbox](Sandbox-Exercise) first.

Git can be used to quickly roll back to a previous version of an application. For example, we might deploy software to a server and realize that we have a critical error and need to roll back to a previous version. Using git, we can roll back to any previous commit. But to do that, we need to find the unique identifier of the commit we want. To do that run the following command in your repo:

    git log

This should display the commit ID, the author, the date and the description. If you have good commit messages, this might be enough to find the commit you want, but if you need more information, you can run the following command:

    git log -p

This will show you the log, but also include the diff of each commit. Find the commit ID that you want to roll back to, it should look something like this "commit 1af5087ac4a6b5a0aa9a9e3ad05f27a09e424d25", of course your ID will be different. Copy that commit ID. Now run the following command, of course put in your ID:

    git checkout {{PUT YOUR ID HERE}}

Your files should change to how they were in that commit. If you run git status, you will see that you are in a temporary state. This isn't a permanent solution, it just rolls you back.