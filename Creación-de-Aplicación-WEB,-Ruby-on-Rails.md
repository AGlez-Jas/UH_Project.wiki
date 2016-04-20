## Aplicación web
Como mencione en la pagina inicial, para la creación de la aplicación web y como lo indica el ejercicio se siguieron los pasos descritos en [http://guides.rubyonrails.org/getting_started.html](http://guides.rubyonrails.org/getting_started.html) sin mayores complicaciones se describen abreviadamente los pasos seguidos para la creación de la aplicación.


***
Primeramente se verificaron las versiones instaladas para las aplicaciones requeridas por ruby on mails:

* Ruby 2.2.4
* Rails 4.2.6
* sqlite3 3.8.9

Con la excepción de _sqlite3_, que ya viene instalado con el diestro de LINUX, las aplicaciones _ruby y rails_ se instalaron desde el ejercicio anterior, por lo cual no fueron necesarios pasos adicionales.

La verificación se hizo en la linea de comandos utilizando la opción _--version_ , por ejemplo:
#####_ruby --version_
resulta ...
#####_ruby 2.2.4p230_

El siguiente paso fue la creación  del nuevo proyecto rails. Se utilizo la línea de comando:

#####_rail new blog_

en donde **"blog"** representa el nombre del proyecto.

Completado la ejecución de la linea de comando, se generaron los directorios y archivos necesarios para el proyecto. Como verificación se corre el proyecto a través de la linea de comando:
 
#####_bin/rails server_

En este punto tuve un error al tratar de correr la aplicación, el error se genero al no tener _javascript_ corriendo. La solución fue modificar el archivo _./blog/gemfile_ agregando las siguientes lineas:

#####_gem 'therubyracer',:platforms=>:ruby_
#####_gem 'execs'_


_**Referencia:** Guion de demostración de framework de desarrollo de web_

****
### Hello, Rails

Hasta este punto es solo un proyecto vacío, que se ejecuta sin generar ninguna acción o mostrar información específica.

Para lograr que nuestra aplicación muestre _Hello, Rails_ el primer paso es generar un controlador con una acción índex utilizando la siguiente linea de comando

#####_bin/rails generate controller welcome index_

y modificar el view controller _app/views/welcome/index.html.erb_ agregando las siguientes líneas:

#####_'Hello, Rails!_

El siguiente paso después de la creación del _"Controller y View"_, es indicar a Rails que se quiere mostrar el mensaje _"Hello, Rails"_, para ello en el archivo _config/routes.rb_ se desconecta la linea **_root 'welcome#index'_**

#####_Rails.application.routes.draw do_
#####_get 'welcome/index'_
#####_root 'welcome#index'_

Hasta este momento al correr la aplicación _(bin/rails server)_ la aplicación mostrara el mensaje de **_Hello Rails!_** al utilizar el navegador de internet **_http://localhost:3000_**


***
###  Creando Recursos, Operaciones CRUD

Un recurso _(RESOURCE)_ es un termino utilizado para una colección de objetos similares, por ejemplo artículos, gente o animales. Estos recursos se pueden crear, leer, actualizar y destruir, a estas operaciones las refiere el texto con el acrónimo [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete).

Para declarar un recurso es necesario agregarlo dentro del archivo _config/routes.b_, para el ejercicio el nombre del recurso es _article_.

#####_resources :articles_







***










[Regreso a inicio](https://github.com/AGlez-Jas/UH_Project/wiki/Creación-de-Aplicación-WEB%2C-Ruby-on-Rails)