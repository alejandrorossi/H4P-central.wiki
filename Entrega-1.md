# Entrega 1
## Casos de uso

## Logueo / Registro de usuarios:
El usuario ingresa a la aplicación, presiona el botón **Ingreso/registro** en la parte superior derecha de la pantalla, este despliega un cuadro con dos pestañas, la primera y seleccionada por defecto es para **loguearse**, ingresa su nombre de usuario/e-mail y contraseña, si los datos completados son correctos al presionar el botón **Ingresar!** se direcciona a la pantalla principal. La segunda pestaña en el cuadro es para registrarse, se le pide al usuario que llene un formulario con los siguientes datos: nombre, apellido, nombre de usuario, edad, e-mail y contraseña, si los datos ingresados son correctos luego de presionar el botón **Registrarse!** el usuario queda registrado en la aplicación. En ambos de muestra un toast en la parte inferior de la pantalla para comunicar que la acción fue realizada con éxito.

## Pantalla principal:
Cuando el usuario se loguea, la pantalla principal lista las publicaciones realizadas por otros usuarios. En estas publicaciones se muestran diversos datos de la mascota comprometida. En la parte superior se encuentra una barra, en la parte izquierda un botón que despliega un menú con la opción para poder salir de la aplicación (desloguearse). En la parte derecha un botón que nos ofrece dos opciones: el poder cargar una nueva mascota y la otra una pantalla de administración.

## Nueva mascota (solo frontend):
Esta opción direcciona a una pantalla donde completando un formulario el usuario puede dar de alta una mascota en la aplicación y a la vez crear una publicación, se piden los siguientes datos: nombre de mascota, especie, descripción, edad (en años o meses), marcar la publicación como pública o privada, cargar imágenes.

## Administración (solo frontend):
Esta opción nos muestra una pantalla en la cual se listan las **Solicitudes** de adopción que se hayan realizado sobre las publicaciones del usuario. También ofrece un listado **Mis publicaciones**, donde se las puede eliminar/editar, y además filtrarlas por distintos criterios.

