En esta pagina vamos a explicar que es el **Login** y su importancia.
Como vimos en la pagina **Circuito Frontend explicado** ya sabemos que disponemos de distintos Módulos como Cliente, Usuario, Proveedor, Producto y Pedido. Y que cada uno de estos se pueden acceder desde el el navegador dependiendo la ruta al cual se le asigno a cada uno de estos módulos.

Bien pero ¿Que pasa si yo no creo un Usuario pero si creo los demás Módulos?
Sonaría ilógico decir que no soy un usuario de la app pero puedo obtener datos, eliminarlos, crearlos y actualizarlos.
Para solventar este inconveniente que haría a la app muy disfuncional.
El **login** va ser nuestro método de **seguridad**, para entrar a la app y poder usarla debemos tener un usuario previamente ya creado.

En caso que no lo tengamos dispondremos de un **Register**.
Cuando nosotros ya dispongamos de un Usuario vamos al login entrando a esta dirección en nuestro navegador **localhost:4200** que por cierto es la ruta raíz y a la que dirigirá si no encuentra una ruta que no se haya programado. En fin, ingresamos el mail como nombre de identificación y la contraseña cifrada.

Así podremos entrar a la aplicación , pero ¿Como es que se nos habilitan las funcionalidades al loguearnos? ¿Y por que no, si no lo hacemos?

Es simple, nuestra **API-REST** esta programada para que al momento de loguearnos verifique si el usuario existe. Sí el usuario existe procederá a darnos un **TOKEN**, este **TOKEN** es la llave que sirve para entrar a la aplicación, que en otras palabras mas técnicas... sirve para poder entrar cada funcionalidad de la aplicación, ya que cada funcionalidad precisa de un **TOKEN**. 
Menos el Register, el Register es el único que no precisa de un **TOKEN** para funcionar.

Entonces este es unos de los métodos de **seguridad** que tiene la aplicación, un **login** que al ser valido el **API-REST** nos dispone de un **TOKEN** y podrías entrar a la app sin problemas. Pero el segundo método de seguridad que veremos en el próximo capitulo son los **ROLES**.

_Service_
El servicio que usaremos es el de **usuario.service.ts** quien contiene el método indicado.

<a href="https://ibb.co/WP1Dy0L"><img src="https://i.ibb.co/ww1JW7f/Captura-de-pantalla-de-2020-08-28-16-20-02.png" alt="Captura-de-pantalla-de-2020-08-28-16-20-02" border="0"></a>

_Component_
El **login.component.ts** dentro de la carpeta component tendrá el llamado al servicio y trabajará sobre él.

<a href="https://ibb.co/KLWNgvj"><img src="https://i.ibb.co/2sd8r47/Captura-de-pantalla-de-2020-08-28-16-19-22.png" alt="Captura-de-pantalla-de-2020-08-28-16-19-22" border="0"></a>

_Vista_
Finalmente, el **login.component.html** un pequeño formulario que es el encargado de esperar los datos requeridos para el login.

<a href="https://ibb.co/2n8KLzW"><img src="https://i.ibb.co/7YgyT3j/Captura-de-pantalla-de-2020-08-28-16-20-35.png" alt="Captura-de-pantalla-de-2020-08-28-16-20-35" border="0"></a>


También podemos decir que el login dispone de una imagen **QR** que al escanearla podemos ir a nuestra app desde nuestro **móvil**.