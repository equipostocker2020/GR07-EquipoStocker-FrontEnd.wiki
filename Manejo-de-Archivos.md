En este capitulo vamos a ver como se suben las imágenes para cada registro del los distintos Módulos.
Esta característica se implemento con la idea de que el usuario final pueda ver en los registros cargados una imagen que represente mejor el concepto. También el usuario puede tener una imagen en su perfil que lo caracterice mejor.

Usaremos como ejemplo el **Modelo de Clientes**.

_Model_

Primero a tener en cuenta es que cada **Modelo** que posea la funcionalidad de cargar imágenes tendrá en su modelo una validación de la misma. Los modelos con esta funcionalidad son usuario, cliente, proveedores y producto.
Esta validación lo que hará es obtener el valor de la imagen y rápidamente preguntar si esta existe, si existe se pondrá en disposición, pero sino existe será seteada un **no-imagen** _(imagen por defecto en blanco)_.

<a href="https://ibb.co/LdP6DZb"><img src="https://i.ibb.co/r2tMKwT/Captura-de-pantalla-de-2020-09-14-00-21-36.png" alt="Captura-de-pantalla-de-2020-09-14-00-21-36" border="0"></a>

_Service_

Creamos un servicio especifico para el **manejo de imágenes** llamado **file-upload.service.ts**, este es el encargado de **renderizar** la imágen en el formato adecuado para mandarcelo al **backend** y que el mismo pueda trabajar.


<a href="https://ibb.co/J2xXzYw"><img src="https://i.ibb.co/FJsGBQL/Captura-de-pantalla-de-2020-09-14-00-24-38.png" alt="Captura-de-pantalla-de-2020-09-14-00-24-38" border="0"></a>


_Component_

Ahora solo es cuestión de utilizar estas herramientas y crear nuestros métodos que trabajarán las imágenes del **frontend**.
El manejo de imágenes se ve reflejado en los componentes encargados de actualizar datos y ese también es el caso del perfil del usuario, por eso en ellos están la siguientes funciones:

**cambiarImagen()** es el encargado de pedir a tu ordenador una **imagen** que el usuario pueda elegir de sus **documentos**, para renderizarla e **instanciarla** en una variable del tipo **ArrayBuffer**. Pero en el caso de querer cambiarla antes de enviar la imagen, este método se encargara de limpiar la anterior para alojar la nueva.

```
cambiarImagen(file: File) {
    this.imagenSubir = file;

    if (!file) {
      return this.imagenTemp = null;
    }

    const reader = new FileReader();
    reader.readAsDataURL(file);

    reader.onloadend = () => {
      this.imagenTemp = reader.result;
    };
  }

```
Así es como se lee un documento del ordenador y se dispone a cargarlo en el componente pertinente. Pero ahora lo que haremos es mandarla al **backend**, para eso usaremos la funcion **subirImagen()**. Quien mandará la imagen para su persistencia en la base de datos.


```
subirImagen() {
    this._fileUpLoadService
      .actualizarFoto(this.imagenSubir, 'usuarios', this.usuario._id)
      .then(img => {
        this.usuario.img = img;
        Swal.fire('Guardado', 'Imagen de usuario actualizada', 'success');
      }).catch(err => {
        Swal.fire('Error', 'No se pudo subir la imagen', 'error');
      });
  }

```

Pero Bien antes de terminar hay algo mas que se tiene que explicar. Resulta ser que como bien sabemos cada modelo tiene un atributo de tipo **img** que es donde se guarda cada imagen de cada registro... pero, solo guarda el nombre del archivo y su formato. A la hora de imprimir esa imagen en el **Html**, el mismo no la interpretara como imagen, sino como un valor de archivo que no podrá imprimir de la forma correcta. es decir no desplegará la imagen desplegará como formato archivo.

La solución que implementamos a este problema son los **Pipe**.

_Un **pipes** es una tubería (pipeline o cauce) consiste en una cadena de procesos conectados de forma tal que la salida de cada elemento de la cadena es la entrada del próximo. Permiten la comunicación y sincronización entre procesos. Es común el uso de búfer de datos entre elementos consecutivos._

Entonces creamos las siguientes clases para luego importarla en el **ngModule** y estas son:

_imagen.pipe.ts_

Se configura para que la imagen no sea leída como formato de archivo sino que se ejecute como una imagen y se visualice en la vista.

<a href="https://ibb.co/KjdHMcd"><img src="https://i.ibb.co/GvyjKfy/Captura-de-pantalla-de-2020-09-14-00-45-19.png" alt="Captura-de-pantalla-de-2020-09-14-00-45-19" border="0"></a>

_pipe.module.ts_

Esta clase exporta el **imagen.pipe.ts** al **ngModule** para su **importación**. 

Bien ahora que ya podemos visualizarlas, es momento de configurar nuestra vista para imprimirlas. Para eso vamos a usar los Pipes.

Miremos este ejemplo, aquí se ve como se ejecuta los **pipes** y como es que trabajan los métodos de los componentes. Enviando el nombre y formato de la imagen cargada para que esta sea renderizada y pueda ser enviada al **backend**

```
    <div class="col-lg-5">
            <div class="card">
                <div class="card-body">
                    <div class="card-body">
                        <h4 class="card-title">Avatar</h4>
                        <h6 class="card-subtitle">Imagen del proveedor</h6>
                        <div class="text-center">
                            <img *ngIf="!imagenTemp" [src]="cliente.imagenUrls" class="avatar">
                            <img *ngIf="imagenTemp" [src]="imagenTemp" class="img-avatar">
                        </div>
                        <input type="file" (change)="cambiarImagen($event.target.files[0])">
                        <br>
                        <br>
                        <button type="button" class="btn btn-success btn-block waves-effect waves-light m-r-10" [disabled]="!imagenSubir" (click)="subirImagen()">
                            <i class="fa fa-save"></i> Cambiar imagen
                        </button>
                    </div>
                </div>
            </div>
        </div>
```