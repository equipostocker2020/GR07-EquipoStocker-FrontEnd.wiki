## Manual técnico Stocker Frontend con Angular.
En la siguiente Wiki explicaremos el funcionamiento **Modelo de vistas** expuesta como **frontend** de nuestro proyecto **Stocker App.**


***

### Breve introducción.
Stocker App es una aplicación que permite el manejo de usuarios, proveedores, productos y clientes para cualquier organización. La idea principal hasta el momento es dejar centralizada toda la información en un mismo lugar donde el cliente pueda tener rápido acceso a la misma. También podrá editar información existente o agregar nueva de ser necesario.
Con Angular vamos a proveer al usuario una sistema de paginas amigables para que pueda interactuar y obtener información.

La aplicación esta construida en **MVC** separada en servicios, en este caso nos vamos a basar en la **documentación** en un sistema de paginas que se comunica y como es que esta construida su arquitectura de archivos, como es que viaja la información y de donde la obtiene.

Diseñamos una **sistema de paginas web** que se encarga de interactuar con el usuario. brindando todas la funcionalidades programadas desde el lado del backend. Ademas, brinda la posibilidad de manejar archivos para que el usuario pueda asignar "avatares" a las diferentes perfiles.

El proyecto Angular se deja disponible y consume directamente un API-REST, en este caso para el backend utilizamos **NodeJS** donde consumimos la aplicación y este mismo persiste los datos en una base de datos no relacional llamada **MongoDB** cerrando el ciclo **MVC** [Backend-end-Stocker](https://github.com/equipostocker2020/GR07-EquipoStocker-BackEnd).

### Indice.
* [Como funciona Angular](https://github.com/equipostocker2020/GR07-EquipoStocker-FrontEnd/wiki/Como-funciona-Angular)
* [Circuito Frontend explicado](https://github.com/equipostocker2020/GR07-EquipoStocker-FrontEnd/wiki/Circuito-Frontend-explicado)
* [Login](https://github.com/equipostocker2020/GR07-EquipoStocker-FrontEnd/wiki/login)
* [Roles](https://github.com/equipostocker2020/GR07-EquipoStocker-FrontEnd/wiki/Roles)
* [Dashboard](https://github.com/equipostocker2020/GR07-EquipoStocker-FrontEnd/wiki/Dashboard) 
* [Manejo de Archivos](https://github.com/equipostocker2020/GR07-EquipoStocker-FrontEnd/wiki/Manejo-de-Archivos)
* [Manual de Usuario](https://docs.google.com/document/d/e/2PACX-1vSJcHfBq2q0k5eNJu_GDSY4HPyu0pn9idgGJsd1OSLeP5Zy9fK9HODBxVraRxeyRq93-Y3X04s0cLnm/pub)
* [TestCases Stocker](https://docs.google.com/spreadsheets/d/e/2PACX-1vT9pxTeBTPdC1rvIK7RIDghn3pQ-NLlLDURB7MbSLyCEeywZj6cc_shcGajYUHHrnhRpcwcPB-84HhK/pubhtml)

