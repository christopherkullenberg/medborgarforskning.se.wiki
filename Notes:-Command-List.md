ToDo: - merged with README.md documentation - Notes WIP

# Local dev without docker
## Virtual environment configuration
cd to ArcsSystem directory where Pipfile is located
-`pipenv install`
-`pipenv shell`
You should now be in the configured virtual environment for the django app

## Static File changes and reading for serving
-`python manage.py collectstatic` - path /var/www/arcs_collected_static/static/ needs to be created and accessible by the local server - check permissions!

## Running the Local Server 
While in the virtual env at ArcsSystem/ directory level
-`python manage.py runserver` should run a local server - defaults should be 127.0.0.1:8000/

# Deploying the Docker hosting containers
## Building images - not necessary for local dev 
`docker-compose up --build -d`
- 1st run requires extra steps to init certificates (see install.sh comments) 

## Shutdown of images
`docker-compose down`

## Redeploying of djangoapp
`docker stop ARCSCore`

`docker-compose up -d --no-deps --build djangoapp`

`docker start ARCSCore`

# Workflows
## Workflows for people with repo commit access

### New Feature Branches
Create New Branch for work off of Master of feature or task name

`git branch featurename`
- naming convention: descriptive of feature in development on that branch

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

### Tagging Scheme
- Release version + details found in README.md in repo root


# Translations
## Collect strings from templates for translation 
Run in the Django App top level - ie ArcsSystem/

`python manage.py makemessages`

Text files with strings for translation will be generated to 

## Generate translations for use in templates once translated
`python manage.py compilemessages` ArcsSystem/locale/

