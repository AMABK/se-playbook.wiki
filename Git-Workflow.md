# The Basics
* `master/main` must always be deployable.
* All changes made through feature branches (pull-request + merge)
* Rebase to avoid/resolve conflicts; merge into master/main
# The Workflow
# Notes
* Only one individual should work on a feature branch at a time
* After a rebase onto a feature branch, you will be required to force push to that branch. This is OK because only one person at a time is working on it.

`# everything is happy and up-to-date in master`<br>
`git status`<br>
`# make sure your working directory is clean`<br>

`# discarding all changes you don't want`<br>
`# If you want to discard all changes in your working directory and start over:`<br>
`git reset --hard`<br>
`git clean -df`<br>

`# checkout master branch`<br>
`git checkout master`<br>
`git pull origin master`<br>