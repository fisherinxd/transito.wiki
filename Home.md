Usando Django
Django es un framework de desarrollo Web , este se enfoca en el modelo mvc donde se distinguen los siguientes archivos : models.py,views.py,urls.py y index.html ; estos 4 tipos de archivos python son la parte principal donde cada uno realiza una parte escencial como por ejemplo:
*models.py ._ contiene una descripción de la tabla de la base de datos , donde tambien podemos editar los distintos elementos que posee (usando codigo python , no 'SQL')
*views.py ._ contiene la lógica de la página, donde declaramos nuestras vistas y donde le vamos a decir que tiene que hacer y que retorna
*index.html ._ no presisamente este archivo html se va a llamar 'index', puede tener cualquier nombre , en este archivo lo vamos a utilizar para hacer el diseño de nuestras plantillas , donde usaremos declaraciones que interprete Django

Instalando Django:
Django esta escrito en codigo python por lo tanto tenemos que instalar la version 2 o 3 de este mismo, por lo general en linux 'Ubuntu' ya llega instalado alguna version pero para constatar que tenemos una abrimos una terminal y procedemos a digitar lo siquiente: 'Python 2.7' o  'Python3' y nos aparecera algo como esto:
----------------
-----------

o si queremos alguna otra version descargamos la que querramos de la pagina oficial https://www.python.org/downloads/ y lo instalamos manualmente el archivo .tar 

luego tenemos que hacer un update para tener actualizados los repositorios de nuestro sistemas asi que en una terminal digitamos : sudo apt-get update
sudo apt-get install python-dev
sudo apt-get install python-setuptools
sudo apt-get install postgresql-server-dev-9.x

sudo easy_install virtualenv

sudo pip install virtualenv





