## Development Workflow

master is production
deveop is staging (all new pull requests will target)


1. Create a topic branch from master
'''
#> git checkout master
#> git checkout -b feature-branch-1
'''

2. Submit a pull request against develop for review
(NOTE: DO NOT DELETE THE BRANCH AFTER IT'S BEEN MERGED TO STAGING!)

3. When the branch has been accepted, deploy master to staging

'''
#> git pull develop
#> rake deploy:staging
'''

4. When the story has been accepted in Pivotal Tracker, submit a pull request against master.