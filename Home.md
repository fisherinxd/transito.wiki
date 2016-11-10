#Usando Django
Django es un framework de desarrollo Web , este se enfoca en el modelo __mvc__ donde se distinguen los siguientes archivos : **models.py** ,**views.py** ,**urls.py** y el **index.html**; estos 4 tipos de archivos python son la parte principal donde cada uno realiza una parte escencial como por ejemplo:
###models.py
Contiene una descripción de la tabla de la base de datos , donde tambien podemos editar los distintos elementos que posee (usando codigo python , no 'SQL')
###views.py
Contiene la lógica de la página, donde declaramos nuestras vistas y donde le vamos a decir que tiene que hacer y que retorna
###index.html
No presisamente este archivo html se va a llamar 'index', puede tener cualquier nombre , en este archivo lo vamos a utilizar para hacer el diseño de nuestras plantillas , donde usaremos declaraciones que interprete Django

#Instalando Django:
Django esta escrito en codigo python por lo tanto tenemos que instalar la version 2 o 3 de este mismo, por lo general en linux 'Ubuntu' ya llega instalado alguna version pero para constatar que tenemos una abrimos una terminal y procedemos a digitar lo siquiente: **Python 2.7** o  **Python3** y nos aparecera algo como esto:
>Python 3.5.2 (default, Aug  8 2016, 10:57:32) 
[GCC 5.4.0 20160609] on linux
Type "help", "copyright", "credits" or "license" for more information.

O si queremos alguna otra versión descargamos la que querramos de la pagina oficial aquí: [Descarga python](https://www.python.org/downloads) .Luego de descargarlo instalamos manualmente el archivo **.tar** 

Seguidamente tenemos que hacer un __update__ para tener actualizados los repositorios de nuestro sistemas, asi que en una terminal digitamos : 
>sudo apt-get update

Luego instalamos todos los paquetes necesarios de python ,para esto digitamos en la terminal:
>sudo apt-get install python-dev
sudo apt-get install python-setuptools

Una caracteristica de Django es que llega con una base de datos por defecto (sqlite). Pero nosotros vamos a trabajar con el gestor de base de datos **Postgres** por lo cual necesitamos instalarlo con el siguiente comando:
>sudo apt-get install postgresql-server-dev-9.x

Ahora necesitamos instalar un entorno virtual para poder manejar nuestros proyectos independientemente por version de este mismo , con el paquete **python-setuptools** que instalamos podemos utilizar el **easy_install** , este nos permite instalar facilmente los paquetes que necesitemos ;ahora con este comando vamos a instalar los paquetes necesarios para que funcione nuestro entorno virtual asi que vamos a la terminal y digitamos:
>sudo easy_install virtualenv

Ahora que tenemos todos los paquetes necesarios para nuestro entorno virtual procedemos a crear uno que en este caso se va a llamar "entorno_demo", digitamos en la terminal:
>virrtualenv /ruta_del_entorno/entorno_demo

Luego que tenemos nuestro entorno virtual procedemos a activarlo de la siguiente manera:
Primero , entramos a la carpeta que se nos creó (entorno_demo):
>cd /ruta_del_entorno/entorno_demo

Segundo ,procedemos a la activacion con la siguiente linea:
>source /ruta/del/entorno/entorno_demo/bin/activate

Ahora que ya estamos dentro del entorno tenemos que instalar una libreria de Postgres para Python y asi poder sincronizar todo correctamente con esta base de datos, así que en la terminal digitamos el siguiente comando:
>pip install psycopg2

( __**pip** ya esta instalado si estamos utilizando Python2 o Python3, tambien se instalara si estamos trabajando en un entorno virtual__ )

Ahora si vamos a instalar Django, solo tenemos que digitar en la terminal lo siquiente:
>pip install django

Si queremos una version especifica solo tenemos colocar seguidamente un **==** y seguido la version de este modo:
>pip install django==1.8

Ahora si vamos a crear nuestro proyecto en Django ,para esto nos situamos en la ruta donde querramos que vaya el proyecto y digitamos en la terminal lo siguiente:
>django-admin.py startproject miproyecto 

Suponiendo que tenemos todo configurado y que esta en marcha nuestra base de datos (en Postgres) vamos a configurar 
un archivo que se crea a lo que iniciamos nuestro nuevo proyecto ,este es el archivo llamado **settings.py** ,lo abrimos y colocamos lo siguien:
 ``` [language]
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'Ejemplo_DB',
        'USER': 'Ejemplo_Usuario',
        'PASSWORD': 'password_usuario',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
 
 ```
Ahora vamos a crear una aplicacion para hacer funcionar todo , para esto nos vamos a la tura que deseemos y digitamos esto en la terminal:
>python manage.py startapp transito

En este punto que tenemos ya casi todo solo nos falta el modelo en python , para que el administrador de Django pueda interpretar los datos para eso tenemos que digitar el siguiente comando en la terminal:
>python manage.py inspectdb > mysite/myapp/models.py

este **inspectdb** lo que hace es determinar una representacion del modelo que usara Django para cada una de las tablas de la base de datos y luego transforma todo eso en codigo Python y finalmente nos crea un archivo **models.py** donde esta todo el codigo generado en la ruta donde se indica en el comando. Como hemos generado el modelo dentro de la aplicacion solo tenemos que migrar todos los datos para que podamos ver los cambios. Para migrar los datos se digita lo siguiente:
>python manage.py makemigrations

>python manage.py migrate

finalmente para acceder al admin de Django y ver los cambios que hemos realizado ,tenemos que crear un super usuario y lo creamos de la siguiente manera en la terminal:
>python manage.py createsuperuser

Ahora si podemos ver lo que hemos hecho asi que tenemos que correr el servidor y entrar a un navegador web en la siguiente [url](127.0.0.1:8000/admin) y para correr el servidor digitamos lo siguiente en la terminal:
>python manage.py runserver

Finalmete si queremos visualizar los datos fuera del admin de Django tenemos que configurar  las vistas y las url's , tambien podemos incluir plantillas para que nuestro trabajo se vea mas estilizado.








