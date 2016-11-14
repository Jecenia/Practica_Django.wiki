# Proceso de Modelado de Django

## Técnologias a usar
* Python
* Django
* Postgres
* psycopg2  
## Proceso a desarrollar
### 1.- Ingresamos a postgres
```python
sudo apt-get update
psql
```
![](https://github.com/Jecenia/Practica_Django/blob/master/Ingreso%20a%20postgres.PNG)

### 2.- Creamos la base de Datos

```python
create database base_practica with owner=postgres;
```
![](https://raw.githubusercontent.com/Jecenia/Practica_Django/master/crear%20base.PNG)
### 3.- Procedemos a copiar el sql a la base
##### 3.1.-  Nos dirigimos a la dirección donde tenemos nuestro sql (Documentos) 
```python
cd Documentos
psql -U postgres -W -h localhost transito_ec < base-respaldo.sql
```
### 3.- Activamos el entorno

```python
source /home/jecenia/misentornos/entorno1/bin/activate
```
https://github.com/Jecenia/Practica_Django/blob/master/entorno.PNG
#### Una vez activado el entorno procedemos a:
### 4.- Creamos el proyecto en Django

```python
django-admin.py startproject miproyecto   (creamos proyecto en DJango) 
```
https://github.com/Jecenia/Practica_Django/blob/master/crear%20proyecto.PNG
##### Luego vamos a ir dentro dle proyecto 
### 4.- Configuramos la base

```python
  'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',  // linea  para postgres
        'NAME': 'transito_ec', / nombre base
	'USER':'postgres',           / nombre usuario base
	'PASSWORD':'******',   /contraseña  base
	'HOST':'127.0.0.1',   
	'PORT':'5432',
    } 
```
#### Esta modificanción se la realiza en el admin.py del proyecto

### 5.- Generamos el modelo d ela base de datos

```python
python manage.py inspectdb > mimodelo.py
```
#### El inspectdb es una herramienta de Django que genera el código dle modelo leyendo las tablas de la base. 
### 6.- Procedemos a migrar la base de datos

```python
python manage.py migrate
```
### 7.- Creamos la aplicación
```python
python manage.py startapp autos
```
### 7.- Creamos el modelado de la aplicación

#### Esto lo realizamos pasando el modelado de que encontramos en mimodelo.py a models.py

6. agregar la app en el settings.py  del poryecto en la parte de INSTALLED_APPS = ( ponemos nombre de nuestra aplicacion 'autos' 
```python
INSTALLED_APPS = (
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'autos', 
)
```
### 8.- Realizamos la actualización de la migración
```python
python manage.py makemigrations autos 
```
### 8.- Procedemos ha realizar las pruebas del shell
### 9.- Creamos el usuario y contraeña para ingresar a la aplicación que hemos hecho con modelado
```python
python manage.py createsuperuser 
```
### 10.- corremos la aplicacion y vamos a abrir el enlace
```python
python manage.py runserver  
```
###### Nota: Se debe tomanr en cuenta que debe ser creado dentro de un entorno virtual  
###### Una vez creado el proyecto los comandos deben  ejecutarse dentro  del mismo
###### La base de datos debe ser creada previamente o si ya la tiene  verificar ninguna relación anterior
###### captura 1 base de datos
