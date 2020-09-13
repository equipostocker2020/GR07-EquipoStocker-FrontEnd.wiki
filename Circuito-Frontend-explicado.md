En esta pagina lo que se intenta explicar es como se genera un **componente** de cada modulo proveído por el backend.
También vamos a explicar cuales son como es que comunicamos los componentes con los **servicios** encargados de la conexión con la **API-REST**.
La existencia de los **models** en Angular para representar objetos con los mismo atributos que consumiremos.

Vamos a explicar como desarrollamos nuestros componentes, es importante antes que nada entender el **circuito** de como viaja la información. Veremos como nos comunicamos con el **API-REST** y como procedemos a desarrollar las datos.
Para entender mejor este procedimiento vamos a poner de ejemplo al modulo **Usuario**, a raíz de entender como funciona **Usuario**, los demás modulos son muy similares. Primero vamos a explicar la siguiente imagen para entender dicho circuito. 

<a href="https://ibb.co/4VPGYvS"><img src="https://i.ibb.co/XCSg305/Captura.png" alt="Captura" border="0"></a>

_**Services**/_
_usuario.services_

Cada Modulo va a tener un service con la siguiente nomenclatura:
* **[Nombre_del_modulo].service.ts**:

En este caso inspeccionaremos el servicio de usuario.
Tenemos que generar una comunicación entre el **API-REST** y nuestro proyecto Angular. Para eso generamos archivos **usuario.services.ts**. Estos son encargados de crear los métodos que se comunican con el **backend**, este mismo corre en el puerto **3000**, entonces es por ese puerto que recibimos y enviamos los datos.  

<a href="https://ibb.co/StMLmwB"><img src="https://i.ibb.co/c6Zm8hQ/Captura-de-pantalla-de-2020-08-28-11-07-08.png" alt="Captura-de-pantalla-de-2020-08-28-11-07-08" border="0"></a>

_**Models**/_
_usuario.models_

Cada Modulo va a tener un model con la siguiente nomenclatura:
* **[Nombre_del_modulo].models.ts**:

Bien una vez que ya tenemos la comunicación con el **backend** vamos a explicar que son los **Models**, estos son representaciones de cada uno de los documentos en la base de datos. Es decir que si tenemos un para usuarios, proveedores, productos, clientes y pedidos. 
¿Y para que lo necesitamos? bueno en el paso siguiente vamos a importar estos **models** para el component adecuado e instanciamos ese método para pasarles los datos tanto del backend como el frontend, en esencia van a actuar como **ORM's**.

<a href="https://ibb.co/StMLmwB"><img src="https://i.ibb.co/c6Zm8hQ/Captura-de-pantalla-de-2020-08-28-11-07-08.png" alt="Captura-de-pantalla-de-2020-08-28-11-07-08" border="0"></a>


_**Components**/_
_Usuario.component / Get_

Ahora si, vamos a ir integrando los **models** necesarios y el **service** indicado para crear la lógica de la vista.
Cada componente que creamos es una **vista** que va asociada al mismo.
Antes de explicar tenemos que saber que cada modulo (usuarios, proveedores, productos, clientes y pedidos) vamos a tener **tres componentes**.

* **[Nombre_del_modulo].component.ts**: En este componente vamos a listar los datos en una vista, usando en **GET** del API-REST.
* **[Actualizar.Nombre_del_modulo.].component.ts**: En este componente vamos a actualizar datos en una vista, usando el **PUT** del API-REST.
* **[Cargar.Nombre_del_modulo].component.ts**: En este Componente vamos a insertar datos en una vista, utilizando el **POST** del API-REST.
* **Delete** : para el **DELETE** no vamos a necesitar un componente único.

Así es son tres componentes para cada modulo. 
El caso de Usuario su componente **cargar** va a ser el **Register** es la única particularidad que tiene el modulo Usuario. Este Register lo vamos a percibir en el login si no tenemos usuario creado. pero ya vamos a explicar esa parte en otro capitulo.

Teniendo en claro esta reglas vamos a ver el **componente usuario** simplemente este se va encargar de hacer una lista de modelos de tipo **Usuario** y **listarlos** en una vista, dando el acceso de poder **eliminar** y **actualizar** en forma de botón. Cuando ese evento que provoca el botón ocurra va a dirigirse a otro component. Pero en el caso del **Delete** no es necesario, ya tiene el método para eliminar en este mismo componente.
Y también no menos importare, tenemos un método buscar que consume del **API-REST** a través del **service** para hacer una **búsqueda** de componentes en el listar.
Todo los **errores** son manejados tanto del lado del **Angular** como del **API-REST** del tipo **Http**.

<a href="https://ibb.co/8rMZb8J"><img src="https://i.ibb.co/WknJ0KQ/Captura-de-pantalla-de-2020-08-28-11-34-00.png" alt="Captura-de-pantalla-de-2020-08-28-11-34-00" border="0"></a>

Finalmente podemos acceder a la vista desde nuestro navegador con localhost:4200/usuario

_**Components**/_
_resgister.component / Post_

Como ya mencionamos antes este modulo usuario es el que el **Post** se llama Registrar, porque lo definimos así, los demás van a llamarse **cargar-[Nombre_del_modulo].component**.
Ya vimos el primer circuito completo para el **GET**, ahora vamos hacer lo mismo para el **register** llamando al **model** indicado y el **servicio** para el **usuario**. Así podemos crear la vista que contenga un formulario para cargar los datos, mandarselo a la **API-REST** y que el mismo haga el **POST** en la **BBDD**.
El nuevo Usuario generado sera almacenado en el **Storage**. Para almacenar los datos en cache del navegador y poder ir de vista en vista sin perder los datos del Usuario en el uso de la app.
Todos los campos obligatorios del formulario y el mismo formulario son administrados por ciertos **manejadores de errores** tanto del lado del **Agngular** como los errores que provienen del **API-REST**, errores de tipo **Http**.

<a href="https://ibb.co/K098DCs"><img src="https://i.ibb.co/GxVr9gM/Captura-de-pantalla-de-2020-08-28-11-52-18.png" alt="Captura-de-pantalla-de-2020-08-28-11-52-18" border="0"></a>

Finalmente podemos acceder a la vista desde nuestro navegador con localhost:4200/register

_**Components**/_
_actualizar-usuario.component / Put_

Ahora vamos a ver como actualizamos los datos en caso de que precisemos una modificación. 
En el **usuario.component** encargado de **listar** los usuarios, cada fila de la tabla perteneciente a un objeto **Usuario** tiene en su ultima columna dos **botones**, el **botón verde** es el **actualizar**, al presionarlo genera un **evento** que cargar los datos de la lista y los manda al **component.actualizar** y automáticamente genera una vista que carga un formulario con los datos de el Usuario para hacer la modificación.
Al aceptar la modificación de formulario, este manda el Usuario modificado al servicio que se encarga de enviarlo al **API-REST** para hacer la persistencia en la **BBDD MongoDB**.
También se van a resetear los datos almacenados en el **Storage** por los nuevos modificados.
Todos los campos obligatorios y que nos e pueden repetir son administrados por ciertos manejadores de **errores** proveniente tanto del **API-REST** del tipo **http** y como del **Angular**.


<a href="https://ibb.co/jftVbmg"><img src="https://i.ibb.co/DWdGzh5/Captura-de-pantalla-de-2020-08-28-12-00-35.png" alt="Captura-de-pantalla-de-2020-08-28-12-00-35" border="0"></a>

Finalmente podemos acceder a la vista desde nuestro navegador con localhost:4200/actualizar-usuario

_Delete_

Finalmente veremos el **Delete**. El mismo se encuentra en el **usuario.component**. Sabemos que la vista de este componente tiene dos botones, el **boton rojo** es encargado de generar el **evento** para eliminar esa fila. Mandando el **ID** del usuario al servicio que se encarga que enviarserlo al **API-REST** para su debida eliminación de datos.

```
 borrarUsuario(usuario: Usuario) {
    if (usuario._id === this._usuarioService.usuario._id) {
      Swal.fire('No puede borrar usuario', 'No se puede borrar a si mismo...', 'error');
      return;
    }
    Swal.fire({
      title: ' Esta seguro?',
      text: ' Esta a punto de borrar a ' + usuario.nombre,
      icon: 'warning',
      showCancelButton: true,
      confirmButtonColor: '#3085d6'
    })
      .then(borrar => {
        if (borrar.value) {
          this._usuarioService.borrarUsuario(usuario._id)
            .subscribe(borrado => {
              this.cargarUsuarios();
            });
        }
      });
  }
```

_Cambio de estados_

Es necesario aclarar que la opción **Delete** fue removida de las ultimas versiones y fue remplazada por el cambio de **Estados**

Los cambio de estados están presente la mayoría de los módulos, estos cambio de estado se componen de **Activo** e **Inactivo** en los módulos de proveedores, clientes y productos
En el caso de pedido cuenta con los cambio de estados de **Preparación**, **Enviado** y **Cancelado**.

Adoptamos esta forma de negar los datos por la razón de que al hacer **Delete** de un registro este se perderá y no tendremos un historial de datos en los módulos.
Es por eso que la se utiliza el **Inactivo** y **Cancelado** para denegar los datos. En su contraparte del **Delete** que se encuentra en el modulo de usuarios.
Toda esta funcionalidades depende podrán ser utilizados dependiendo del **Rol** asignado.

Ejemplo de cambio de estado en el HTML de Clientes.
```
<td class="w200" *ngIf="this._usuarioService.usuario.role == 'ADMIN_ROLE' || this._usuarioService.usuario.role =='SALES_ROLE'">
       <select [(ngModel)]="cliente.estado" name="role" class="form-control w140" (change)="cambiarEstado(cliente)">
                                          <option value="ACTIVO">ACTIVO</option>
                                          <option value="INACTIVO">INACTIVO</option>
                                      </select>
                            </td>
```
El mismo invoca al método **cambiarEstado(cliente)** que se le pasa el id del modelo en cuentión.

```
  cambiarEstado(cliente: Cliente){
    this._clienteService.actualizarCliente(cliente)
    .subscribe ((resp: any) => {
    });
  }
```
Este método se comunica con el **Servicio** pertinente haciendo la actualización de los estados.


Es así como se completa el circuito. Repasando toda la lógica necesaria para hacer un **ABM**.
Así se generan los demás módulos con sus respectivos archivos y rutas.
Esta lógica la vamos a repetir en los demás módulos.