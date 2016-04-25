El sitio [OpenShift](https://openshift.redhat.com), ofrece la publicación de la aplicación de  manera gratuita y sencilla.

Ofrece la conexión directa al sitio de control de versiones [GitHub](https://github.com/). También es posible manejarla desde la linea de comandos en LINUX y directamente desde el sitio su WEB.


Tiene un inconveniente al tratar de instalar la aplicación en el sitio, y según las referencias consultadas el problema esta al tratar de  instalar  la aplicación nokogiri. Aquí se muestra un extracto del reporte generado.

`````
Installing nokogiri (1.6.7.2) 
Gem::Installer::ExtensionBuildError: ERROR: Failed to build gem native extension.

`````

Esta situación se presenta de igual manera al tratar de generar la carga de la aplicación desde la pagina web OpenShift o al tratar de hacerlo desde la linea de comandos directamente de la computadora.

Extrañamente el ejemplo publicado funciona perfectamente al parecer por que no hace uso de bases de datos.


Link en OpenShift: https://openshift.redhat.com/app/console/application/570f156289f5cfa94e0000ce-blogapp