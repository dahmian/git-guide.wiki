### Recipe
    git pull --rebase
    git push

### Step by Step Breakdown
This recipe is the most simple form of uploading your changes. Often this is all you will need, but it only works when your working on on an established branch. It's also assuming that there are no merge conflicts.

Download other people's changes before uploading your own.
> git pull --rebase

Upload your changes
> git push

### Variants
##### Dealing with Conflicts
Conflicts happen when you try to merge changes. This can happen when try to download changes. Git usually resolves changes itself, but sometimes it needs your help. In this example, git pull --rebase ran into a conflict because someone else made a change to the same file and line that I changed. So git informed me that there was a conflict. If I do a git status, I can see which files are in conflict. If I open up the file in conflict I see this:

    <<<<<<< HEAD
    my change
    =======
    someone else's change
    >>>>>>> someone else's commit message

The >, = and < markers tell me what are my changes and what are the downloaded changes. To resolve the merge I modify the file appropriately, merging in changes manually as needed. Just make sure to remove all the markers when you're done. Then I mark the conflict as being fixed by running the add command, and telling git that everything is resolved.
    add file
    git rebase --continue

Git is actually very good at giving you help. So if you forget a command, running git status will usually help you.