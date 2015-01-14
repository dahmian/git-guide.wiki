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
Conflicts happen when you try to merge changes. This can happen when try to download changes. Git usually resolves changes itself, but sometimes it needs your help.