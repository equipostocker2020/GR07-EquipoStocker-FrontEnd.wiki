En este capitulo explicaremos que son los **Role** y su importacia.

Una vez que ya entendimos como funcionan el sistema de logueo ( importante para enteder este capitulo ) veremos el sistema de asignacion de **Roles**.

_¿Que son los Roles?_ 

Son **privilegios** que se le asigna a cada usuario para que tengan **acceso** a ciertas funcionalidades de la aplicación, también existe la posibilidad de un acceso total y otra en la que tiene un permiso de solo lectura / consulta.
Nos econtraremos en el menú de Roles con :

### ROLES
* ADMIN_ROLE: El Rol de administrador tiene acceso total a toda la app, pudiendo realizar todas las funcionalidades de la misma y asignar Roles a los demás usuarios.
* USER_ROLE: El Rol de usuario, solo puede consultar datos, verlos pero no tiene permiso para crearlos, ni actualizarlos ni eliminarlos.
* SALES_ROLE: El Rol de venta, tiene el permiso de usar las funcionalidades del los módulos de cliente y pedido.
* DEPOSIT_ROLE: El Rol de deposito, tiene el privilegio de utilizar las funcionalidades de los módulos de proveedor y producto.

_¿Para que nos sirven los Roles?_

Sirven para, cuando un usuario se loguee **no tenga a disposición todas las funcionalidades de la app**. Ya que es muy peligroso. Un **usuario malicioso** podría loguearse solo para cancelar todos los datos uno por uno.
Es por eso que el **administrador** es el encargado de asignarle Roles a cada usuario logueado.

¿Como funciona el asignamiento de roles?

Bien cuando nosotros creamos el usuario numero uno, el primer usuario de la aplicación, este va a tener permisos de **Administrador**. Los demás usuarios que se vayan registrando y logueando tendrán solo el Rol de **usuario por defecto**. Sin poder hacer mas que consultar los módulos, pero es el administrador el encargado de cambiarte los Roles sus puestos de trabajo a cada usuario. 

El modelo Usuario dispone de un campo para almacenar el estado del Rol que sera asignado en **usuario.component.html** y como vemos en la imagen, este dispone de una lista que según el Rol elegido se llamará un evento **cambiarRole()** pasandole el valor a cambiar. Recordar que el único que pude hacer este cambio de roles es el _usuario con permisos de administrador_.

<a href="https://ibb.co/t8T5Wt1"><img src="https://i.ibb.co/Pwv8fnV/Captura-de-pantalla-de-2020-09-12-19-49-05.png" alt="Captura-de-pantalla-de-2020-09-12-19-49-05" border="0"></a>

El metodo llama al servicio adecuado para hacer la actualización del estado.

```
  cambiarRole(usuario: Usuario){
    this._usuarioService.actualizarUsuario(usuario)
    .subscribe ((resp: any) => {
    });
  }
}
```
