### Recipe
    git add new.txt
    git commit -v

### Step by Step Breakdown
Make a new file
> touch new.txt

Add the file to a pending commit. Include as many files as needed.
> add new.txt

Tell git that you are ready to finalize the commit. The -v flag is for verbose, a diff of your commit
> commit -v

Git will display information about the commit, and prompt you for a text description of the commit. Because you used the -v flag, git displays a diff of your commit right below a listing of the files in your commit. Take the time to verify that your commit is correct by reviewing the files and the diff.

To finalize the commit, just write a commit message and save the message to disk. If you don't want to commit, just quit without writing to disk.

### Variants
##### Add repeatedly
    git add one.txt
    git add two.txt
    git commit -v
##### Add multiple files with wild cards
    git add *.txt
    git commit -v

##### Add folders
    git add foldername
    git commit -v

Note that this will add all files inside the folder "foldername". Git does not actually store folders in version control, it stores files with their folder pathnames. So if you try to add folder with no files in it, nothing will happen.