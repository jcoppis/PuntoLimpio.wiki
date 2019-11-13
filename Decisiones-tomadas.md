## Decisiones tomadas

* calculos para determinar el punto de recoleccion mas cercano de usuario.
     * Tambien usado para generar el itinerario del camion desde el punto de recoleccion al lugar de reciclaje.




Decisiones tomadas (calculos para determinar el punto de recoleccion mas cercano de usuario (y tambien usado para generar el itinerario del camion desde el punto de recoleccion al lugar de reciclaje), el porqué de las relaciones unidireccionales desde las tablas intermedias a las extramas (ej.: Reporte--ManyToOne-->Usuario), uso de Derby como DB local para los test, la tabla *Item* tiene la lista de items reciclables para los puntos de recoleccion y lugares de reciclaje, tabla *itinerario* [Javito], separacion de paquetes segun nombre de calse y cambio de ultimo momento a paquetes por tipo)
Cuando pasa un camion a recolectar los items por el/los puntos de recoleccion para llevarlos al lugar de reciclaje, los items dentro de la tabla *Reporte* son marcados con el atributo reciclado (true) para saber que no estan mas en el punto de recoleccion, pero si para ver en el historial.

Tabla Itinerario: cuando aluien en el sistema agrega un item en el reporte, este llama al servicio externo de camiones pidiendo sus horarios. Este verifica contra el Punto de recol. que haya pasado su capacidad y de ser asi, se genera el itinetrario correspondiente para que el camion pase por el PR en una fecha determinada.