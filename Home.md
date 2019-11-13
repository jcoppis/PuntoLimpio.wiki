# Sistema de Soporte a Puntos Limpios

* Este sistema lleva el control e historial de los puntos de recoleccion itinerantes así como de los puntos de reciclaje. Así mismo detecta cuando el volumen en un punto de recolección itinerante es lo suficiente para que un camión recolector pase para trasladarlo a un lugar de reciclado y genera una fecha de recolección en el itinerario.
Además tiene estadisticas del usuario, como todos los items reciclados, volumen por fecha y/o total.

* [Link](https://drive.google.com/file/d/1QPK8AgvQ_2qZds_yrtlfQUEitfCzBwt0/view) a la descripcion completa del proyecto.
* Diagrama de entidad relación
<p align="center">
  <img alt="DER PL" src="https://github.com/jcoppis/PuntoLimpio/blob/master/diagrams/PuntoLimpio-DER.png">
</p>

Como se puede ver en la imagen la tabla **Reporte** está relacionada con **Usuario**, **Item** y **PuntoRecoleccion** para que el usuario ingrese items en un punto de recolección y despúes consultar los distintos reportes que se pueden apreciar sobre el usuario y los items reciclados.

En la tabla **Historial** se puede apreciar la relación hacia las tablas **LugarReciclaje** y **Reporte**. Esto se debe a que al consultar el historial de un lugar de reciclaje se tengan los datos del usuario con sus item reciclados, además del punto de recolección de donde fueron recolecctados y por supuesto el lugar de reciclaje donde fueron reciclados.

Tambien sirve para consultar el volumen total que fue reciclado, ya que esto sirve para saber la ayuda brindada a las ONGs a las que se les brindó el material reciclado para su re utilización.

* Diagrama de secuencia
<p align="center">
  <img alt="package diagram" src="https://github.com/jcoppis/PuntoLimpio/blob/master/diagrams/sequence%20diagram.jpg">
</p>

En el diagrama de secuencia se muestra la creación de un reporte. Esto implica que se pase por parametro al controlador de Reporte: cantidad (de items) y IDs de **Usuario**, **Item** y **PuntoRecolección**.

ReporteDAO es el encargado de darle el respectivo *ID* a UsuarioDAO, ItemDAO y PuntoRecolecciónDAO para que busquen la instancia correspondiente y la retornen para luego poder persistir el Reporte.

Con esas instancias (*Si no hubo alguna con error*) más una fecha, que se crea al momento de persistir el reporte, se realiza la persistencia del reporte y se retorna una código 201 indicando que la transacción se realizó con éxito. De lo contrario el código de respueta será 404 indicando que hubo uno o varios errores al buscar el usuario, item y/o punto de recolección.

* Diagrama de paquetes
<p align="center">
  <img alt="package diagram" src="https://github.com/jcoppis/PuntoLimpio/blob/master/diagrams/package%20diagram.jpg">
</p>

En el diagrama de paquetes se observa como dividimos el proyecto y de que forma interactuan entre si.
Dentro de la carpeta *src* separamos las clases en *puntolimpio*, *DAOs*, *Controllers* y *Models* para tener una correcta división de los objetos.
Por otra parte creamos la carpeta test donde desarrollamos los mismos utilizando la librería *JUnit*.

El paquete *puntolimpio* posee las clases *EMF(Entity Manager Facory)* el cual es es el conector entre el dao y la bbdd, la interface *DAO* y la clase *implDAO* que es la clase base de la cual extienden las demás del package *DAOs*.