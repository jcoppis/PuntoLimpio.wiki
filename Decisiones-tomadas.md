## Decisiones tomadas
[<- Home](https://github.com/jcoppis/PuntoLimpio/wiki/Home)

* Cálculos para determinar el punto mas cercano: Este método es utilizado tanto por *puntoRecoleccionDAO* así como también *itinerarioDAO*. 

    En *puntoRecoleccionDao* se utiliza para determinar cual es el mas cercano hasta un usuario dado. En cambio en *itinerarioDao* se calcula el lugar de reciclaje mas próximo a la hora de generar el itinerario de un camión desde el punto de recolección hasta el lugar de reciclaje. 


* Porqué de las relaciones unidireccionales desde las tablas intermedias a las extremas (ej.: Reporte--ManyToOne-->Usuario).

     Decidimos no implementar relaciones bidireccionales y solo desde las tablas intermedias (*reporte-->usuario*, *reporte-->ítem*, *reporte-->puntoRecoleccion*) por que generaban errores en tiempo de ejecución y por que las consultas son generadas sobre dichas tablas intermedias.


* Uso de Derby como DB local para los test.

    Utilizamos Derby para generar una base de datos local con la cual poder correr los tests necesarios para el proyecto y que no queden inconsistencias en la misma.


* La tabla *Item* posee la lista de ítems reciclables para los puntos de recolección y lugares de reciclaje.

     Decidimos que la tabla ítem posea la lista de reciclables para todos los lugares de recolección como así también los puntos de recolección.    

* Tabla *itinerario*.

     Cuando alguien en el sistema agrega un ítem en el reporte, éste llama al servicio externo de camiones pidiendo sus horarios. El reporte verifica contra el Punto de recolección que haya pasado su capacidad y de ser así, se genera el itinerario correspondiente para que el camión pase por el punto de recolección en una fecha determinada.


* División de paquetes según nombre de clase y cambio de ultimo momento a paquetes por tipo.

    Como primer diseño habíamos implementado una clasificación de clases en paquetes por objeto, es decir, cada paquete con el DAO, el controller y el modelo de cada uno. Luego nos dimos cuenta que siguiendo las buenas practicas aprendidas en la carrera era mas conveniente dividir por tipo (*controller*, *DAO*, *model*).


* Historial de lugar de reciclaje.
Cuando pasa un camión a recolectar los items por el/los puntos de recolección para llevarlos al lugar de reciclaje, los items dentro de la tabla *Reporte* son marcados con el atributo reciclado (true) para saber que no están mas en el punto de recolección, pero si para ver en el historial.


* Nacionaliza de Postman.

   Usamos esta herramienta para verificar el correcto funcionamiento de la aplicación 'pegandole' a los endpoints correspondientes de la API.


* Persistencia de datos.

    Como base de datos elegimos MySQL ya que era la que proveía un proyecto ejemplo proporcionado por la cátedra, el cual nos sirvió de guía para el desarrollo de la app.
