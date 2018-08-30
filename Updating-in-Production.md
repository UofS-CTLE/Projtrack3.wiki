If you want to update the application running in the production environment, just run a `git pull origin master` at the root of the git repository on the web server.

If changes have been made to the database system, you should run `./build.sh migrate` in order to bring the database up to date. The source code for the `migrate` command can be viewed [here](https://github.com/UofS-CTLE/Projtrack3/blob/f4a4ef72eb62ab392949c1e0c73491f77044794c/ctleweb/build.sh#L42). If there are any errors while updating the database, you'll need to troubleshoot on the spot.

## ***IMPORTANT***

**DO NOT** pull `master` if there is a known issue. After the beta phase, any known bugs in the code SHOULD NOT make it to the web server. If you are aware that your commit breaks something, *fix it.*
