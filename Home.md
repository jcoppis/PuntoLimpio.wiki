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

decisiones tomadas (calculos para determinar el punto de recoleccion mas cercano de usuario (y tambien usado para generar el itinerario del camion desde el punto de recoleccion al lugar de reciclaje), el porqué de las relaciones unidireccionales desde las tablas intermedias a las extramas (ej.: Reporte--ManyToOne-->Usuario), uso de Derby como DB local para los test, la tabla *Item* tiene la lista de items reciclables para los puntos de recoleccion y lugares de reciclaje, tabla *itinerario* [Javito], separacion de paquetes segun nombre de calse y cambio de ultimo momento a paquetes por tipo)
Cuando pasa un camion a recolectar los items por el/los puntos de recoleccion para llevarlos al lugar de reciclaje, los items dentro de la tabla *Reporte* son marcados con el atributo reciclado (true) para saber que no estan mas en el punto de recoleccion, pero si para ver en el historial.

Tabla Itinerario: cuando aluien en el sistema agrega un item en el reporte, este llama al servicio externo de camiones pidiendo sus horarios. Este verifica contra el Punto de recol. que haya pasado su capacidad y de ser asi, se genera el itinetrario correspondiente para que el camion pase por el PR en una fecha determinada.
