In order to prevent any broken commits from making it in to the production version, we'll be using a manual patching system. Instead of running a regular `git pull`, navigate into the root of the git repository in your workspace and run `git format-patch -1 HEAD`. This will produce a `.patch` file that should then be transferred to `ssh://ctleweb.scranton.edu/var/www/html/` and applied to the production version using the `patch` utility. The syntax for this command is:
```
git apply --stat file.patch # show stats.
git apply --check file.patch # check for any errors before applying. 
git am < file.patch # apply the patch finally. 
```
I strongly recommend running these steps in order to make sure that any patching errors are caught in time.
