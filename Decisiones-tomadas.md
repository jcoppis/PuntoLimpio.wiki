## Decisiones tomadas

* Cálculos para determinar el punto mas cercano: Este método es utilizado tanto por *puntoRecoleccionDAO* así como también *itinerarioDAO*. 

    En *puntoRecoleccionDao* se utiliza para determinar cual es el mas cercano hasta un usuario dado. En cambio en *itinerarioDao* se calcula el lugar de reciclaje mas próximo a la hora de generar el itinerario de un camión desde el punto de recolección hasta el lugar de reciclaje. 


* Porqué de las relaciones unidireccionales desde las tablas intermedias a las extremas (ej.: Reporte--ManyToOne-->Usuario).

     Decidimos no implementar relaciones bidireccionales y solo desde las tablas intermedias (*reporte-->usuario*, *reporte-->ítem*, *reporte-->puntoRecoleccion*) por que generaban errores en tiempo de ejecución y por que las consultas son generadas sobre dichas tablas intermedias.


*Uso de Derby como DB local para los test, la tabla *Item* tiene la lista de items reciclables para los puntos de recoleccion y lugares de reciclaje, tabla *itinerario* [Javito], separacion de paquetes segun nombre de calse y cambio de ultimo momento a paquetes por tipo)
Cuando pasa un camion a recolectar los items por el/los puntos de recoleccion para llevarlos al lugar de reciclaje, los items dentro de la tabla *Reporte* son marcados con el atributo reciclado (true) para saber que no estan mas en el punto de recoleccion, pero si para ver en el historial.

Tabla Itinerario: cuando aluien en el sistema agrega un item en el reporte, este llama al servicio externo de camiones pidiendo sus horarios. Este verifica contra el Punto de recol. que haya pasado su capacidad y de ser asi, se genera el itinetrario correspondiente para que el camion pase por el PR en una fecha determinada.