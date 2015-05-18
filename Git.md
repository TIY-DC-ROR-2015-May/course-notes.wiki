Recall Kyle's orange truck analogy:

* `git add <path/to/file>` - puts oranges (files) on the palette
* `git commit` - shrinkwrap the palette and put it on a truck
  * You'll want to configure your editor with git so that commit messages open up in an editor you can use
  * You can also `git commit -m "A commit message"` to add a message from the command line and skip the editor
* `git push` - drive the truck to its destination (Github, probably) and drop off the contents
  * To be more specific you might want to do `git push origin master` (or whatever your branch is)
  * You'll need to add `-u` (or `--set-upstream`) to create the branch on Github the first time you push to a new branch (including the first time you push to master)

Other useful commands

* `git status` - shows what's been added, what's changed, and quick references of what you might want to do
* `git log` - shows the history of commits
* `git diff` - show exactly what changes have been made since the last commit