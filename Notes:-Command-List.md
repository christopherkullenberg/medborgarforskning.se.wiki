ToDo: - merged with README.md documentation - Notes WIP

# Deploying the Docker hosting containers
## Building images
docker-compose up --build

# Workflows
## Workflows for people with repo commit access

Create New Branch for work off of Master of feature or task name

`git branch featurename`

### Merging to master
1. Merge latest Master to branch 
- while in branch - `git pull origin master`
- resolve any conflicts with merge on the branch
2. Run tests: `python manage.py test`
3. Request review of feature in dev team chat
4. If approved proceed with merge and resolve conflicts:

`git checkout master`

`git pull origin master`

`git merge branchname`

Verify the site is working by running tests again after resolving conflicts.

`git push origin master`



# Translations
Run in the Django App top level - ie ArcsSystem/

`python manage.py makemessages`

`python manage.py compilemessages`