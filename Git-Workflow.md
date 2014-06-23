## Development Workflow

### Create your new topic branch from master
```
> git checkout master
> git checkout -b feature-branch-1
```
### Submit a pull request for your topic branch against develop for review
**(NOTE: DO NOT DELETE THE BRANCH AFTER IT'S BEEN MERGED TO STAGING!)**

###When the branch has been accepted, deploy master to staging
```
> git pull develop
> rake deploy:staging
```

### When the story has been accepted in Pivotal Tracker, submit a pull request against master.
### Deploy production with:
```
> rake deploy:production
```