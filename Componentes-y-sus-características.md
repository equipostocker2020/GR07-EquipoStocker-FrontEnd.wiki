En esta pagína lo que se intenta explicar es como se genera un componente de cada modelo proveído por el backend.
Tambien vamos a explicar cuales son como es que comunicamos los componentes con los servicios.
La existencia de los modelos en Angular para representar objetos con los mismo atributos que consumiremos.

Vamos a explicar como desarrollamos nuestros componentes, es importante antes que nada entender el circuito de como viaja la información. Veremos como nos comunicamos con el API-REST y como procedemos a desarrollar las datos.
Para entender mejor este procedimiento vamos a poner de ejemplo al model Usuario, a raiz de entender como funciona Usuario los demas modelos son muy similares. Primero vamos a explicar la siguiente imagen para entender dicho circuito. 

<a href="https://ibb.co/4VPGYvS"><img src="https://i.ibb.co/XCSg305/Captura.png" alt="Captura" border="0"></a>

_Services_

Tenemos que generar una comunicación entre el API-REST y nuestro proyecto Angular. Para eso generamos archicos ts Services. Estos son encargados de crear los métodos que comunica con el backend, este mismo corre en el puerto 3000, entonces es por ese puerto que recibimos y enviamos los datos.  

<a href="https://ibb.co/StMLmwB"><img src="https://i.ibb.co/c6Zm8hQ/Captura-de-pantalla-de-2020-08-28-11-07-08.png" alt="Captura-de-pantalla-de-2020-08-28-11-07-08" border="0"></a>

-Model-
Bien una vez que ya tenemos la comunicación con el backend vamos a explicar que son los Models, estos son representaciones de cada uno de los documentos en la base de datos. Es decir que si tenemos un para usuarios, proveedores, productos y clientes. 
¿Y para que lo necesitamos? bueno en el paso siguiente vamos a importar estos models para el component adecuado e instanciamos ese método para pasarles los datos tanto de backend como el frontend, en esencia van a actuar como ORM's.

<a href="https://ibb.co/StMLmwB"><img src="https://i.ibb.co/c6Zm8hQ/Captura-de-pantalla-de-2020-08-28-11-07-08.png" alt="Captura-de-pantalla-de-2020-08-28-11-07-08" border="0"></a>

_Component_

Ahora si, vamos a ir integrando los models necesarios y el service indicado para crear la lógica de la vista.
Cada componente que creamos es una vista que va asociada al mismo.
Antes de explicar tenemos que saber que cada modulo (usuarios, proveedores, productos y clientes) vamos a tener 3 componentes.

* **[Nombre_del_modulo].component.ts**: En este componente vamos a listar los datos en una vista, usando en GET del API-REST.
* **[Actualizar.Nombre_del_modulo.].component.ts**: En este componente vamos a actualizar datos en una vista, usando el PUT del API-REST.
* **[Cargar.Nombre_del_modulo].component.ts**: En este Componente vamos a insertar datos en una vista, utilizando el POST del API-REST.
* DELETE : para el delete no vamos a necesitar un componente único.

Así es son tres componentes para cada modulo. 
El caso de Usuario su componente **cargar** va a ser el **Register** es la única particularidad que tiene el modulo Usuario. Este Register lo vamos a percibir en el login si no tenemos usuario creado. pero ya vamos a explicar esa parte en otro capitulo.

Teniendo en claro esta reglas vamos a ver el **componente usuario** simplemente este se va encargar de hacer una lista de modelos de tipo Usuario y listarlos en una vista, dando el acceso de poder eliminar y actualizar en forma de botón. Cuando ese evento que provoca el botón ocurra va a dirigirse a otro component. Pero en el caso del delete no es necesario, ya tiene el método para eliminar en este mismo componente.
Otro importante que debemos tener en cuenta es que los datos van a ser guardados en el Storage, pero para eso es necesario que el mismo haga un login, pero ya lo explicaremos.
Y también no menos importare, tenemos un método buscar que consume del API-REST para hacer una búsqueda de componentes en el listar.

<a href="https://ibb.co/8rMZb8J"><img src="https://i.ibb.co/WknJ0KQ/Captura-de-pantalla-de-2020-08-28-11-34-00.png" alt="Captura-de-pantalla-de-2020-08-28-11-34-00" border="0"></a>

Para entender mejor esto que estamos explicando, vamos a ir paso por paso repasando como se fue desarrollando este Modelo Frontend. Para eso vamos a usar de ejemplo a Usuario. Que explicando este componente, repetiremos con los demás como mencionamos antes.

