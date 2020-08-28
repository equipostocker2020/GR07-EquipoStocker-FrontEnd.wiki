## Manual técnico Stocker Frontend con Angular.
En la siguiente Wiki explicaremos el funcionamiento **Modelo de vistas** expuesta como **frontend** de nuestro proyecto **Stocker App.**


***
**Punto de inicio de la aplicación Angular.**

Primero vamos a ver como es que Angular funciona para así una vez sepamos como trabaja explicar como programamos las paginas de StockerApp.
Analizaremos la **raíz del proyecto**. 

_server_

El archivo **server** se genera automáticamente al crear un proyecto Angular, el mismo utiliza unos métodos para ubicar el proyecto.
También en el mismo vamos a poder configurar en que **puerto** va a correr el proyecto angular. Nosotros lo definimos para que corra en el puerto **4200** asi que al levantar el proyecto y dirigirnos a nuestro navegador preferido, podremos ingresar a la aplicación dirigiéndonos al **"http://localhost:4200/"** y podremos visualizar la primera vista.

```
const express = require('express');
const path = require('path');
const app = express();

app.use(express.static(__dirname + '/dist/stocker-frontend-angular'));
app.get('/*', function(req, res) {
    res.sendFile(path.join(__dirname +
        '/dist/stocker-frontend-angular/index.html'));
});
app.listen(process.env.PORT || 4200);
```
_main_

Este archivo **TypeScript** siempre va a ser el primer archivo JavaScript en ejecutar la lógica. Como vemos el **main** ejecuta a partir de unos métodos el Componente **AppModule**, cual posteriormente explicaremos que es lo que contiene.

```
import { enableProdMode } from '@angular/core';
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';

import { AppModule } from './app/app.module';
import { environment } from './environments/environment';

if (environment.production) {
  enableProdMode();
}

platformBrowserDynamic().bootstrapModule(AppModule)
  .catch(err => console.error(err));

```

_app.component.css_

Aquí simplemente vamos a presentar el estilo de todos las vista. Es el **CSS** que abarca toda la aplicación. Si bien luego podemos ir creando mas componentes que tengan su propio estilo, pero en este caso abarca todos los componentes que nacen de la carpeta app.

<a href="https://ibb.co/gyHvddJ"><img src="https://i.ibb.co/6YVv88F/Captura-de-pantalla-de-2020-08-27-20-01-46.png" alt="Captura-de-pantalla-de-2020-08-27-20-01-46" border="0"></a>

_index_

Es importante saber de que trata el **index** también. Este archivo **HTML** es el primer raiz que a partir de el selector **"<app-root>"** vamos a hacer un inlude del HTML que se encuentra en la carpeta app, cual explicaremos de que trata esa carpeta contenedora del componente AppModule también.
Ademas es aquí donde agregamos las etiquetas **scripts** y **link** para traer **Bootstrap** que es una biblioteca multiplataforma o conjunto de herramientas de código abierto para diseño de sitios y aplicaciones web.

<a href="https://ibb.co/vBqck9c"><img src="https://i.ibb.co/QcQJM0J/Captura-de-pantalla-de-2020-08-27-18-16-28.png" alt="Captura-de-pantalla-de-2020-08-27-18-16-28" border="0"></a>

Una vez que ya entendemos las caracteristicas de los archivos en la raiz, vamos a ver como se comunica con los primeros archivos de nuestro proyecto.
Como vimos en el **main**, este llama al **AppModule** y el **index** hace un inlude del html **app.component**, estos arhivos que solicita la raiz se encuentran dentro de la carpeta app. Entonces nos adentraremos a explicar en que consiste la siguiente carpeta.

Al entrar podemos encontrar ciertos archivos de configuración generales que determinaran los componentes que vamos a usar y donde debe buscar las vistas.

_app.module_

El módulo de de la raíz, que se denomina convencionalmente AppModule y reside en un archivo llamado app.module.ts. Iniciar su aplicación por bootstrapping la NgModule raíz. Aqui vamos a tenes todos los componentes que hemos creado. Es el NgModule contenedor de todos los Módulos creados. también en los imports se incluye las dependencias que requerimos para ciertas funcionalidades.

<a href="https://ibb.co/px5Xt9C"><img src="https://i.ibb.co/R9dHxVL/Captura-de-pantalla-de-2020-08-26-12-27-54.png" alt="Captura-de-pantalla-de-2020-08-26-12-27-54" border="0"></a>

_app.routing_

Ademas podemos encontrar el modulo del sistema de rutas: llamado **RouterModule**. Rutas de la aplicación: es un array con un listado de rutas que nuestra aplicación soportará. Enlaces de navegación: son enlaces HTML en los que incluiremos una directiva para indicar que deben funcionar usando el sistema de **routing**.
Configuramos para que en la ruta raiz por defecto sea la pagina **login**.
Este archivo va a estar en forma de selector en el html de app.component.

<a href="https://ibb.co/vz00xtp"><img src="https://i.ibb.co/YjHH7rm/Captura-de-pantalla-de-2020-08-27-17-27-21.png" alt="Captura-de-pantalla-de-2020-08-27-17-27-21" border="0"></a>

_app.component.html_

Lo importante que debemos saber es que aquí vamos a hacer un include del **app.routing** dandole el TS para que pueda redirigir a todas las rutas definidas. también se hace un inlude del footer. Como hemos mencionado antes el app.routing esta configurado para que en la ruta raiz levante automáticamente el login.

```
<router-outlet></router-outlet>
<app-footer></app-footer>
```

***
**Desarrollo de la app Stocker**

Ahora bien, ya sabemos como funciona. Podemos adentrarnos mas al desarrollo del StockerApp.
Primero hechemos un vistazo como funciona el login.

-login-
