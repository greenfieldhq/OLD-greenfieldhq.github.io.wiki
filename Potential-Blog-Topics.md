### Tutorial about building and serving ember out of rails /public?
Notes from exchange on slack,

eric [1:12 PM] @ryan: https://github.com/LaunchAcademy/rescue_mission/blob/master/Rakefile#L19-L41
GitHub LaunchAcademy/rescue_mission rescue_mission - Rails and Ember CLI clone of StackOverflow

eric [1:13 PM] basically just need to run `ember build` and pass in the path to the rails public directory

dave [1:14 PM] Yea or just drop the files anywhere and do some nginx config. No reason they have to be in rails/public

eric [1:15 PM] you probably dont need all the stuff in there. The `subtree` stuff was just to only push the rails directory up to heroku

eric [1:19 PM] that task is also assuming you have a production branch to mirror what's actually in production.
- So it checks out production, merges the latest master in
- runs the `ember build` that adds all the static assets to the rails public directory
- makes another commit if something has changed from building/adding the static assets
- then pushes only the rails directory to heroku since you don't need anything in the other directory after running the build
- creates a release tag if it should
- goes back to whatever branch you were on (edited)