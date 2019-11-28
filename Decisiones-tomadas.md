## Decisiones tomadas
**[Volver al Home](https://github.com/jcoppis/PuntoLimpio/wiki/Home)**

### Cálculos para determinar el punto mas cercano: Este método es utilizado tanto por **PuntoRecoleccionDAO** así como también **ItinerarioDAO**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;En **PuntoRecoleccionDAO** se utiliza para determinar cual de todos los puntos de reolección es el más cercano a un usuario dado. En cambio en **ItinerarioDAO**, es para calcular el lugar de reciclaje mas próximo a un punto de recolección a la hora de generar el itinerario de un camión y poder llevar los items a reciclar al lugar más cercano. 


### El porqué de las relaciones unidireccionales desde las tablas intermedias a las extremas (ej.: Reporte--ManyToOne-->Usuario)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Decidimos no implementar relaciones bidireccionales, solo desde las tablas intermedias (*reporte-->usuario*, *reporte-->ítem*, *reporte-->puntoRecoleccion*) por que generaban errores en tiempo de ejecución y por que las consultas que involucran multiples clases son generadas sobre dichas tablas intermedias.


### Uso de Derby como DB local para los test

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Utilizamos Derby para generar una base de datos local con la cual poder correr los tests necesarios para el proyecto y que no queden inconsistencias en la misma. Además, cada vez que se corren los test la base se genera de nuevo previendo que haya quedado basura de una ejecución de tests anterior.


### La tabla **Item** posee la lista de ítems reciclables para los puntos de recolección y lugares de reciclaje

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Interpretamos que la tabla ítem posee la lista de reciclables para todos los lugares de recolección como así también los puntos de recolección.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Tuvimos en consideración que los puntos de recolección podían tener distintas listas de items reciclables, pero para ello habría que hacer una tabla relacionando **Item** y **PuntoRecoleccion**. Descartamos la idea ya que nos pareció más natural tener una lista única como se explicó más arriba.

### Tabla **Itinerario**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cuando alguien en el sistema agrega un ítem en el reporte, éste llama al servicio externo de camiones pidiendo sus horarios. El reporte verifica contra el Punto de recolección que haya pasado su capacidad y de ser así, se genera el itinerario correspondiente para que el camión pase por el punto de recolección en una fecha determinada.


### División de paquetes según nombre de clase y cambio de ultimo momento a paquetes por tipo

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Como primer diseño habíamos implementado una clasificación de paquetes por grupo de clases. Es decir, cada paquete con el DAO, el controller y el modelo de cada uno (Ej.: *Paquete usuario*: Usuario, UsuarioDAO y UsuarioController). Luego nos dimos cuenta que siguiendo las buenas practicas aprendidas en la carrera era mas conveniente dividir por tipo (ej.: paquete *controller*, *DAO*, *model* y *puntolimpio*).


### Historial de lugar de reciclaje

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cuando pasa un camión a recolectar los items por el/los puntos de recolección para llevarlos al lugar de reciclaje, los items dentro de la tabla *Reporte* son marcados como reciclado (reciclado = true) para saber que no están mas en el punto de recolección, pero si para ver en el historial.


### Postman / Emacs ([restclient-mode](https://github.com/pashky/restclient.el))

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Usamos estas herramientas para verificar el correcto funcionamiento de la aplicación 'pegandole' a los diferentes endpoints de la API ya que no contamos con una vista (web page).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Pueden encontrar ejemplos de consultas a los endpoints [aquí](https://github.com/jcoppis/PuntoLimpio/blob/dev/consultas.txt)


### Persistencia de datos

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Como base de datos elegimos MySQL ya que era la que proveía un proyecto ejemplo proporcionado por la cátedra, el cual nos sirvió de guía para el desarrollo de la app.

**[Volver al Home](https://github.com/jcoppis/PuntoLimpio/wiki/Home)**