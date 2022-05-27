Historia Actor Model
En los años 70 Carl Hewitt y Alan Kay se dieron cuenta que sus programas eran demasiados lentos y que estos se quedaban sin memoria demasiado rápido, El programa que intentaban desarrollar era un sistema de envió de mensajes y fue este el problema el que los llevo a idear el Actor Model.
Consideramos a un actor como una unidad fundamental de computación, es “eso” que toma un mensaje y realiza un cómputo basado en aquel mensaje.

 Definición
un actor es considero una unidad primitiva fundamental de la computación, un actor es el recibe un mensaje y hace un cómputo basado en aquel mensaje, un actor es como una idea bastante similar a lo que hacemos en programación orientada a objetos: El objeto recibe un mensaje y ese mensaje hace algo dependiendo del mensaje que recibió.

Una diferencia fundamental que destaca de los actores es que son totalmente independientes uno del otro y nunca podrían compartir memoria, cabe mencionar que un actor también puede mantener un estado privado para que no pueda ser modificado de una forma directa por otro actor.

Propiedades de un Actor:
Decimos que un actor es un proceso con una dirección, esta dirección es la forma en como vamos a enviar el mensaje a otro actor, sabemos que los actores pueden tener varias direcciones o puede que se dé el caso de que tenga una solo dirección, de esta forma puede asignar una sola dirección a varios directores, de esta manera es posible satisfacer las demandas de tráfico en caso de que un actor no sea suficiente.
