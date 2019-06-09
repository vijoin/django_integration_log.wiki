# Django Tutorial:

## Create Repo

### Entrar al Repo
![Entrar al repo](img/1.png)

### Crear el repo
![](img/2.png)

### Obtener la ruta del repo para clonarlo
![](img/3.png)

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

## Crear app, superusuario y modelo inicial

```
python3 manage.py startapp integration
python3 manage.py createsuperuser
```


```
class Integration(models.Model):
    """ Main model to register all integrations """

    sequence = models.CharField(max_length=10)
    date = models.DateTimeField()
    user_id = models.CharField(max_length=100)
    line_ids = models.CharField(max_length=100)

    def __str__(self):
        return "[{}] - @{} - {}".format(self.sequence,
                                        self.user_id,
                                        self.date,
                                        )
```

## Agregar la app al settings.py
en la variable INSTALLED_APPS, agregar el elemento 'integration'

```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',

    'integration'
]
```

## Crea las tablas y campos

```
python3 manage.py makemigrations
python3 manage.py migrate
```


## Registrar el modelo en el admin
En el archivo integration/admin.py incluir:

```
from django.contrib import admin
from integration.models import Integration


@admin.register(Integration)
class IntegrationAdmin(admin.ModelAdmin):
    pass
```

## Probar en la interfaz
Ingresa a localhost:8000/admin

### Log In
![Log In](img/4.png)

### Agrega un registro de integracion
![Log In](img/5.png)

### Completa el formulario
![Log In](img/6.png)

### Verifica tu registro en la lista
![Log In](img/7.png)

### Agrega Modelo Integration Lines
Integration/models.py

```
class IntegrationLines(models.Model):
    """Integration Details"""

    module_id = models.CharField(max_length=100)  #m2o hacia integration.module
    repository_id = models.CharField(max_length=100)  #m2o hacia integration.repository
    server_id = models.CharField(max_length=100)  #m2o hacia integration.server
    db_id = models.CharField(max_length=100)  #m2o hacia integration.server.bd
    description = models.TextField(max_length=100)
    state = models.CharField(max_length=100,
                             choices=[('draft', 'Draft'),
                                      ('testing', 'Testing'),
                                      ('confirmed', 'Confirmed'),
                                      ('production', 'Production')])
    validator_ids = models.CharField(max_length=100)  #m2m to users

    def __str__(self):
        return "{} - {}".format(self.module_id, self.state)
```


## Registrar el modelo en el admin
En el archivo integration/admin.py incluir:

```
@admin.register(IntegrationLines)
class IntegrationLines(admin.ModelAdmin):
    pass
```

## Agregar otros modelos
```
class IntegrationModule(models.Model):

    name = models.CharField(max_length=100)
    author_id = models.CharField(max_length=100)  #m2o hacia res.partner
    description = models.TextField()

    def __str__(self):
        return self.name

class  IntegrationRepository(models.Model):

    name = models.CharField(max_length=100)
    description = models.TextField()

    def __str__(self):
        return self.name

class  IntegrationServer(models.Model):

    name =  models.CharField(max_length=100)
    description =  models.TextField()

    def __str__(self):
        return self.name

class  IntegrationServerDB(models.Model):

    name =  models.CharField(max_length=100)
    server_id = models.CharField(max_length=100)
    description =  models.TextField()

    def __str__(self):
        return self.name
```

## Registrar los modelos
En el archivo integration/admin.py incluir:

```
@admin.register(IntegrationModule)
class IntegrationModuleAdmin(admin.ModelAdmin):
    pass

@admin.register(IntegrationRepository)
class IntegrationRepositoryAdmin(admin.ModelAdmin):
    pass

@admin.register(IntegrationServer)
class IntegrationServerAdmin(admin.ModelAdmin):
    pass

@admin.register(IntegrationServerDB)
class IntegrationServerDBAdmin(admin.ModelAdmin):
    pass

```