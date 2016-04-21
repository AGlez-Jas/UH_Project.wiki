## Aplicación web
Como mencione en la pagina inicial, para la creación de la aplicación web y como lo indica el ejercicio se siguieron los pasos descritos en [http://guides.rubyonrails.org/getting_started.html](http://guides.rubyonrails.org/getting_started.html) sin mayores complicaciones se describen abreviadamente los pasos seguidos para la creación de la aplicación.


***
Primeramente se verificaron las versiones instaladas para las aplicaciones requeridas por ruby on rails:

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

Luego de declarado el recurso _articles_ será necesario 

1.Generar un Controlador

#####_$ bin/rails generate controller articles_

El resultado de esta línea de comandos se puede observar como una clase generada dentro de la cual es posible definir los métodos:

#####_class ArticlesController < ApplicationController_
#####_end_


generada dentro del archivo _app/controllers/articles_controller.rb_


2.Incluir una acción dentro del controlador,para el ejercicio solo se define el método _new_

#####_class ArticlesController < ApplicationController_
#####    _def new_
#####    _end_
#####_end_


3.Crear los templates y formas, para ello hay que generar un nuevo archivo _app/views/articles/new.html.erb_

#####_<%= form_for :article, url: articles_path do |f| %>_
 _<p>_
    _<%= f.label :title %><br>_
    _<%= f.text_field :title %>_
  _</p>_
 
  _<p>_
    _<%= f.label :text %><br>_
    _<%= f.text_area :text %>_
  _</p>_
 
_<p>_
    _<%= f.submit %>_
  _</p>_
#####_<% end %>_


La creación de artículos se define al generar un método dentro app/controllers/articles_controller.rb

#####_class ArticlesController < ApplicationController_
#####    _def new_
#####    _end_

#####    _def create_
#####    _render plain: params[:article].inspect
#####    _end_

#####_end_

Posteriormente es la creación del model en Rails a través de la linea de comando:

````$ bin/rails generate model Article title:string text:text````

La ejecución de la línea de comandos anterior genera varios archivos entre los que destacan _app/models/article.rb_ y db/migrate/123456797_create_articles.rb_ (el ultimo es solo un ejemplo y es diferente para cada caso) empleados para generar la estructura de la base de datos.

Los archivos de migración generados por Ruby, son clases que simplifican la creación y modificación de las tables en base de datos.

Como ejemplo:

````
class CreateArticles < ActiveRecord::Migration
  def change
    create_table :articles do |t|
      t.string :title
      t.text :text
 
      t.timestamps null: false
    end
  end
end
````

El siguiente paso dentro del ejercicio permite almacenar datos dentro de dentro de la base, para ello hay que modificar el archivo _app/cotrollers/articles_controller.rb_

````
def create
  @article = Article.new(article_params)
 
  @article.save
  redirect_to @article
end
 
private
  def article_params
    params.require(:article).permit(:title, :text)
  end
````

👍 El modelo Rails puede ser inicializado con sus respectivos atributos, automáticamente mapeados dentro de su columna en la base de datos.

Para mostrar un articulo almacenado en la base de datos es necesario agregar la action  _app/controllers/articles_controller.rb_

````
class ArticlesController < ApplicationController
  def show
    @article = Article.find(params[:id])
  end
  
  def show
    @article = Article.find(params[:id])
  end
 
  def new
  end
````

y su vista (_view_) creando un nuevo archivo _app/views/articles/show_:

````
<p>
  <strong>Title:</strong>
  <%= @article.title %>
</p>
 
<p>
  <strong>Text:</strong>
  <%= @article.text %>
</p>
````

o si queremos mostrar la lista de datos almacenados...

_app/views/articles/index.html_

````
<h1>Listing articles</h1>
 
<table>
  <tr>
    <th>Title</th>
    <th>Text</th>
  </tr>
 
  <% @articles.each do |article| %>
    <tr>
      <td><%= article.title %></td>
      <td><%= article.text %></td>
    </tr>
  <% end %>
</table>
````

:+1:***Aqui podemos probar nuestros avances( bin/rails server )***

En este punto el ejercicio indica como crear ***links*** para navegar entre páginas 

por ejemplo: *app/views/welcome/index.html*

`````
<h1>Hello, Rails!</h1>
<%= link_to 'My Blog', controller: 'articles' %>

`````
_app/views/articles/index.html.erb_
````
<%= link_to 'New article', new_article_path %>

`````


_app/views/articles/new.html.erb_
````
<%= form_for :article, url: articles_path do |f| %>
  ...
<% end %>
 
<%= link_to 'Back', articles_path %>
````

Para actualizar registros se agregan el metodo *update* dentro del archivo *app/controllers/articles_controller.rb*
````
def create
  @article = Article.new(article_params)
 
  if @article.save
    redirect_to @article
  else
    render 'new'
  end
end
 
def update
  @article = Article.find(params[:id])
 
  if @article.update(article_params)
    redirect_to @article
  else
    render 'edit'
  end
end
 
private
  def article_params
    params.require(:article).permit(:title, :text)
  end
````

Para actualizar registros se agregan el metodo *update* dentro del archivo *app/controllers/articles_controller.rb*
````
def create
  @article = Article.new(article_params)
 
  if @article.save
    redirect_to @article
  else
    render 'new'
  end
end
 
def update
  @article = Article.find(params[:id])
 
  if @article.update(article_params)
    redirect_to @article
  else
    render 'edit'
  end
end
 
private
  def article_params
    params.require(:article).permit(:title, :text)
  end
````
Y se edita el archivo *app/views/articles/index.html.erb* para hacer que se muestre el link *"SHOW"*

````

<table>
  <tr>
    <th>Title</th>
    <th>Text</th>
    <th colspan="2"></th>
  </tr>
 
  <% @articles.each do |article| %>
    <tr>
      <td><%= article.title %></td>
      <td><%= article.text %></td>
      <td><%= link_to 'Show', article_path(article) %></td>
      <td><%= link_to 'Edit', edit_article_path(article) %></td>
    </tr>
  <% end %>
</table>
`````

Basicamente el rails permite facilita el manejo  de las bases de datos (Crear, Leer, Actualizar y Borrar registros) a través de la creación de métodos dentro de la clases y establecimiento de acciones.
También es notorio la simplicidad con se generan las vistas *views* 








***










[Regreso a inicio](https://github.com/AGlez-Jas/UH_Project/wiki/Creación-de-Aplicación-WEB%2C-Ruby-on-Rails)