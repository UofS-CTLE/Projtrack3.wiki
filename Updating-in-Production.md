If you want to update the application running in the production environment, just run a `git pull origin master` at the root of the git repository on the web server.

## ***IMPORTANT***

**DO NOT** pull `master` if there is a known issue. After the beta phase, any known bugs in the code SHOULD NOT make it to the web server. If you are aware that your commit breaks something, *fix it.*
