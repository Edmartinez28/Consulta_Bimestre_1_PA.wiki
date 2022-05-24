•	Almacenar Información.

•	Recibir mensajes de otros actores.

•	Enviar mensajes a otros actores.

•	Crear actores hijos

La información que un actor contiene no debe ser modificada por otro actor secundariamente, por ejemplo: un actor A no puede establecer otros procesos que cambien el estado del Actor B sin enviar un mensaje al actor B solicitándole que realice ciertos cambios y pueda devolver un mensaje de vuelta al Actor A, de esta manera permite resguardar la información que contienen los actores.
 
Los actores reciben mensajes los cuales, por lo general asíncronos, esto quiere decir que no es asegurado que sucedan en un cierto orden secuencial. 
También podemos decir que los actores simplemente puedan procesar un mensaje a la vez, por lo mismo pueden ser muy útiles al momento de crear actores en una cierta dirección esto es como otro punto favorable, los actores tienen la capacidad de crear actores hijos, esto en el caso de que el hijo tarde un cierto tiempo de espera, el actor padre puede enviar un mensaje a su actor hijo para que lo pueda recibir cuando se acabe de crear.

