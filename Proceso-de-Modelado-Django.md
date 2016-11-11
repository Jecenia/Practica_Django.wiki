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
### 2.- Creamos la base de Datos

```python
create database base_practica with owner=postgres;
```
### 3.- Procedemos a copiar el sql a la base
##### 3.1.-  Nod dirigimos a la dirección donde tenemos nuestro sql (Documentos) 
```python
cd Documentos
psql -U postgres -W -h localhost transito_ec < base-respaldo.sql
```
### 3.- Activamos el entorno

```python
source /home/jecenia/misentornos/entorno1/bin/activate
```
#### Una vez activado el entorno procedemos a:
### 4.- Creamos el proyecto en Django

```python
django-admin.py startproject miproyecto   (creamos proyecto en DJango) 
```
##### Luego vamos a ir dentro dle proyecto 
### 4.- Configuramos la base

```python
  'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',  // linea  para postgres
        'NAME': 'transito_ec', / nombre base
	'USER':'postgres',           / nombre usuario base
	'PASSWORD':'postgres',   /contraseña  base
	'HOST':'127.0.0.1',   
	'PORT':'5432',
    } 
#### Esta modificanción se la realiza en el admin.py del proyecto
### 5.- Generamos el modelo d ela base de datos

```python
python manage.py inspectdb > mimodelo.py
```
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