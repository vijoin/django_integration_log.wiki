# Django Tutorial:

## Create Repo

## Create Project
```
 mkdir  django_integration_log
 cd django_integration_log/
 python3 -m venv django
 source django/bin/activate
 PS1='\u:\W\$ '
 pip install django pillow
 cd django/
 django-admin startproject integration_log
 git init
 git remote add origin git@github.com:vijoin/django_integration_log.git
 nano .gitignore # Add db.sqlite3 and *.pyc
 git add -A
 git commit -m "Initial Commit"
 git push origin master
```