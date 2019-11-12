# 
***
Titulo

* descr. breve

* link al tp donde es la descripcion completa

* [DER Punto Limpio](https://drive.google.com/file/d/1CfBmCVaY7lM5V1F3EsX6hZR2H-cJJptp/view?usp=sharing)
* otros diagr (de paquetes, secuencia, etc)
decisiones tomadas (calculos para determinar el punto de recoleccion mas cercano de usuario, el porqué de las relaciones unidireccionales desde las tablas intermedias a las extramas (ej.: Reporte--ManyToOne-->Usuario), uso de Derby como DB local para los test, la tabla *Item* tiene la lista de items reciclables para los puntos de recoleccion y lugares de reciclaje, tabla *itinerario* [Javito], separacion de paquetes segun nombre de calse y cambio de ultimo momento a paquetes por tipo)
Cuando pasa un camion a recolectar los items por el/los puntos de recoleccion para llevarlos al lugar de reciclaje, los items dentro de la tabla *Reporte* son marcados con el atributo reciclado (true) para saber que no estan mas en el punto de recoleccion, pero si para ver en el historial.
