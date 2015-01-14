### Recipe
    git rm file.txt
    git commit -v

### Step by Step Breakdown
Remove a file, or files, from version control
> git rm file.txt

Tell git that your ready for a commit
> git commit -v

Git will prompt you to write a commit message

### Variants
##### Remove multiple files with wild cards
> git rm *.txt

##### Remove folder needs the -r flag
> git rm -r foldername