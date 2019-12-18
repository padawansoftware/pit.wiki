## Branches

### master

Is a stable branch. It contains the last release of the project. This branch must only contain stable code and not code in development state.

### development

Is an unstable branch. It contains the latest changes coded, but not yet included in a new release.

## Development guide

In order not to mess up the master repository with multiple branches, pushing new branches to the repository is not permitted. If you want to contribute follow these steps

### Add new functionality

1. Create a fork of the repository in your account
2. Create a new branch starting from development and include your code there
3. Open a new Pull Request with your changes that points to development branch

### Add bug fix

1. Create a form of the repository in your account
2. Create a new branch starting from master and include your code there
3. Open a new Pull Request with your changes that points to master branch and tag it as a bug
4. Open a new Pull Request with your changes that points to development branch and tag it as a bug
  4.1 If your code in master is compatible with the state of development branch, no changes are needed
  4.2 If your code in master is not compatible with the state of development branch, you will either have to create a branch from master
