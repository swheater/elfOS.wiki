## Release

### Change master

    git checkout master
    git merge XpYmZ-dev
    git push

### Create tag

    git checkout XpYmZ-dev
    git tag XpYmZ
    git push --tags

### Remove XpYmZ-dev

    git push origin :XpYmZ-dev
    git branch -d XpYmZ-dev

### Create new branch

    git checkout -b ApBmZ-dev
    git push -u origin ApBmZ-dev
