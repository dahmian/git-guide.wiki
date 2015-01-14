Make a new file
> touch new.txt

Add the file to a pending commit. Include as many files as needed.
> add new.txt

Tell git that you are ready to finalize the commit. The -v flag is for verbose, a diff of your commit
> commit -v

Git will prompt you for a commit message, this is just text description of the commit. Git does this by opening a text editor. Once you write a message and save, the commit will be finalized. If you don't want to make a commit, just quit the file editor without saving the message to disk.