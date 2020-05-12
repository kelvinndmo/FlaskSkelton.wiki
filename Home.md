Welcome to the FlaskBoilerPlate wiki!

# WorkFlow
- We are going to be using the feature-branch workflow.
- The core idea behind the Feature Branch Workflow is that all feature development should take place in a 
  dedicated branch instead of the master branch. This encapsulation makes it easy for multiple developers to work 
  on a particular feature without disturbing the main codebase. It also means the master branch will never contain broken code, which is a huge advantage for continuous integration environments.

# How it works

- The Feature Branch Workflow assumes a central repository, and master represents the official project history. 
  Instead of committing directly on their local master branch, developers create a new branch every time they 
  start work on a new feature. Feature branches should have descriptive names, like animated-menu-items or 
  issue-#1061. The idea is to give a clear, highly-focused purpose to each branch. Git makes no technical 
  distinction between the master branch and feature branches, so developers can edit, stage, and commit changes 
  to a feature branch.

# Start with the master branch
All feature branches are created off the latest code state of a project. This guide assumes this is maintained and updated in the master branch.
```
git checkout master
git fetch origin
git reset --hard origin/master
```
This switches the repo to the master branch, pulls the latest commits and resets the repo's local copy of master to match the latest version.

