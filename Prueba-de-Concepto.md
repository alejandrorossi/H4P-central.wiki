
# Prueba de concepto de Hero for Pets

### User stories
* Como usuario deseo acceder a una plataforma web de Hero for paws
* Como usuario deseo poder loguearme al aplicativo
* Como usuario deseo poder ver las mascotas disponibles en adopción
* Como usuario deseo poder suscibirme a la adopción de una mascota
* Como sysadmin deseo saber si algun usuario se suscribió a una mascota consultando la base de datos

### Generalización de tareas desprendidas de las US

La descomposición de tareas se realizaron principamente separadas en dos partes, Frontend y backend. Procedimos (para mayor agilidad) en la creación de los proyectos por separado, teniendo en cuenta que cada uno tiene su especialidad, se prosiguió con cada desarrollador con un proyecto independiente.

Habiendo discutido previamente  las funcionalidades que se interconectan entre ambos proyectos procedimos a trabajar, conectando por las siguientes funcionalidades:
* registro de usuario logueado desde frontend a backend
* obtención del listado de mascotas disponibles, con su nombre, especie y descripción 
* suscripción de usuario logueado a la adopción de una mascota
* impacto en BBDD de cantidad de usuarios suscriptos a mascota

La conexión se ha hecho mediante REST desde frontend al backend

Se ha eliminado de la POC la funcionalidad de comentar ya que se encuentra fuera de lo deseado para la aplicación. Es decir, tras la planificación y diseño del proyecto se decidió no tener en el dominio dicha funcionalidad que no corresponde a la lógica de negocio buscada.


