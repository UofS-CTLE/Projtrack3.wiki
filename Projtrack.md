Projtrack is an application used to track projects worked on by a group. This is the third major version of the software and a total rewrite from the last two versions. The software is highly specialized for a particular need in a university setting, but may be modified as necessary. Refer to the `LICENSE` file at the root of the repository for information on forking and contributing.

# Managing Projects
The default forms provided by Projtrack should make project management fairly self-explanatory. In order to change a project from open to closed (or vice versa) you must **edit** the project and change the `True/False` value in the `Completed` field.
# Generating Reports
The report generator is fairly user-friendly and uses a single form page for user interaction. The `Show Stats` option creates statistics on metrics like number of projects per user, per type, per department, and gathers some data on hours spent on projects. All other options apply filters to the dataset.	
# The Admin Page
The admin page should, for stability reasons, only be accessible to some developers using the system. The admin page exposes a system giving full control over all contents of the database, including the login system. Database objects may be added, removed, or edited from this screen. This is, however, discouraged in favor of using the Projtrack UI to modify database contents.
