# 📄 Manual técnico. 

### Objetivo  del Manual Técnico
Brindar la información correspondiente para comprender el funcionamiento interno y como está desarrollada el Geoportal de Vacunación.

### Conocimientos Previos
Los conocimientos que se deben de tener para las personas que modificarán o administrarán el Geoportal de Vacunación son:
* Conocimiento acerca del lenguaje de programación JAVA.
* Utilización de la herramienta Spring Boot.
* Conocimiento de HTML con Thymeleaf, CSS y JavaScript.
* Conocimiento de Bases de Datos en postgresql.

### Software y Herramientas Utilizadas
* Lenguaje de programación Java.
* Gestor de Base de Datos.
* Entorno de desarrollo en IntelliJ para la programación.
* Entornos de desarrollo en Datagrip para la base de datos
* Navegador Google Chrome

### Estructura del proyecto
<div align="center">
<img src="https://user-images.githubusercontent.com/29487743/125141386-2eed7500-e0d2-11eb-9602-2d9fb1e555c9.png" >
</div>

La estructura del proyecto está dividida en paquetes y carpetas, para empezar la parte de la vista o front-end está dentro de la carpeta “resources”, dentro de esta carpeta encontramos 2 subcarpetas “static” tiene los archivos de estilo CSS, JavaScript e Imágenes, y  “templates” donde se encuentran los archivos .HTML que son el esqueleto o la estructuración de la página web.

Lo correspondiente a la programación o back-end se encuentra dividido en paquetes. En “controller” se encuentran los controladores que se encargan de responder a las peticiones que un usuario realiza en la página web (POST, GET). El paquete “service” es la encargada de toda la lógica de negocio de la aplicación como procesamiento de datos, implementación de funciones o administración de recursos externos como bases de datos.

Los repositorios son clases que encapsulan la lógica necesaria para tener acceso a orígenes de datos, se está utilizando para el manejo de métodos que permiten obtener información de la base de datos.

### Documentación de Métodos de Controllery
Los controlador (map, index, personas, ipersonas) no contienen ni reciben nada, es decir que, solamente resuelven la vista a mostrar, por medio de las rutas establecidas en las anotaciones de RequestMapping; el controlador "inpersonas" es el encargado de recibir el modelo que se le envía por
medio del formulario y procede a guardar los datos en la base de datos

_Controller, vista map, index_

![map-index](https://user-images.githubusercontent.com/29487743/125143538-47f92480-e0d8-11eb-83eb-77ba7fe63bd6.PNG)

_Controller "inpersonas"_

![inpersona](https://user-images.githubusercontent.com/29487743/125145816-2ac85400-e0e0-11eb-9eeb-ebe4fc672529.PNG)

### Capa de Servicios
En esta sección se encuentra la lógica de negocio de los procesos de la base de datos. Se encuentra una interfaz por cada uno de los modelos creados, estas interfaces contienen los métodos para que sean implementados y listos para desarrollar la lógica.

_Servicio de Centros de Vacunación_
<div align="center">
<img src="https://user-images.githubusercontent.com/29487743/125146246-1a18dd80-e0e2-11eb-970f-92a6905af6e9.PNG" >
</div>

_Servicio de Personas Vacunadas_
<div align="center">
<img src="https://user-images.githubusercontent.com/29487743/125146248-1ab17400-e0e2-11eb-80b0-04f83f7ccdef.PNG" >
</div>

_Servicio de Leaflet_
<div align="center">
<img src="https://user-images.githubusercontent.com/29487743/125146247-1ab17400-e0e2-11eb-9d2c-581f615ed361.PNG" >
</div>

### Spring Security
Se utilizó una configuración especial para restringir el acceso a los modulos del administrados para usuarios que no hayan iniciado sesión, esta configuración es por medio de una dependencia llamada Spring Security y se establecen ciertas reglas la cual la importante es donde se le define un controlador que empiece con “/map/**” necesita tener permisos de administrador para acezar a esas rutas. También se necesita establecer un método que permita el acceso a las carpetas que contienen los css, imágenes y javascripts.

![ss](https://user-images.githubusercontent.com/29487743/125146594-d0c98d80-e0e3-11eb-9f90-d89db067571c.PNG)

## Tablas Base de Datos
Nombre de la base: **pruebaspring**

![WhatsApp Image 2021-07-09 at 11 54 08 PM](https://user-images.githubusercontent.com/29487743/125153493-4e57c280-e111-11eb-82b8-36d8433c6d1b.jpeg)
![WhatsApp Image 2021-07-09 at 11 53 48 PM](https://user-images.githubusercontent.com/29487743/125153494-4e57c280-e111-11eb-8dfe-33259d0b374c.jpeg)
![WhatsApp Image 2021-07-09 at 11 53 37 PM](https://user-images.githubusercontent.com/29487743/125153495-4e57c280-e111-11eb-986b-2c667ca9e2fd.jpeg)


