En esta pagína lo que se intenta explicar es como se genera un componente de cada modelo proveído por el backend.
Tambien vamos a explicar cuales son como es que comunicamos los componentes con los servicios.
La existencia de los modelos en Angular para representar objetos con los mismo atributos que consumiremos.
Para lograr que funcione el ABM que proponemos en las vistas tenemos que tener en cuenta lo siguiente, que para cargar los datos que existen en nuestra BBDD vamos a necesitar comunicanos con nuestra API-REST y hacer un get, 
lo cual es un componente para un GET / Obtener.
Otro componente sera solo para el POST / Insertar.
Y finalmente otro componente sera solo para el PUT / Actualizar.
Mientras que para el DELETE / Borrar no va a ser necesario.
Este sistema de ADM lo vamos a repetir en los componente como usuarios, proveedores, productos y clientes.

Para entender mejor esto que estamos explicando, vamos a ir paso por paso repasando como se fue desarrollando este Modelo Frontend. Para eso vamos a usar de ejemplo a Usuario. Que explicando este componente, repetiremos con los demás como mencionamos antes.

