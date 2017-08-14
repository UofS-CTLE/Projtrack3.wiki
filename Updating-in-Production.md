If you want to update the application running in the production environment, just run a `git pull origin master` at the root of the git repository on the web server.

## ***IMPORTANT***

**DO NOT** pull `master` if there is a known issue. After the beta phase, any known bugs in the code SHOULD NOT make it to the web server. If you break something, *fix it.*

After the initial release (v3.0.3), code should only be allowed to run in production if it has the `:shipit:` squirrel logo in the release notes. This will show up as :shipit: at the end of the release notes.