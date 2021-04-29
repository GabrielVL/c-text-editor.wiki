D) Algoritmos desarrollados

Garbage Collector:

En este caso, el algoritmo dedicado al garbage collector, ha sido basado en el proceso de manejo de memoria y las clases implementadas dentro del proyecto para cumplir con este objetivo. En este caso la clase que compone las variables, tiene un espacio específico para denotar cuántas veces dicha variable ha sido referenciada en memoria, para que cuando el garbage collector realice un parseo de las variables que se van agregando en memoria debido a un scope o simplemente a la secuencia del programa, el Garbage collector pueda liberar los espacios en los que se encuentran las variables que tienen un nùmero de referencias igual a cero.

El garbage collector se encargará entonces de pasar uno o varios espacios que se encontraban en estado de ocupados a estar libres para poder almacenar en ellos nuevos datos y que el programa no llegue a quedarse sin espacio para su funcionamiento en un momento determinado.


RAM:

El algoritmo creado para la administración y visualisación de la memoria ram es de los más complejos dentro del programa, ya que este debe de manejar los nuevos datos que se van añadiendo luego de cada lìnea de código. Debe analizar qué tipo de informaciòn recibe, para luego determinar cuánto espacio requerirá en memoria y finalmente encontrar un espacio libre para colocar esta nueva información, todo esto debe de quedar almacenado y bien especificado para que posteriormente el servidor pueda enviar todos estos datos al cliente y que a este se le muestren en pantalla, además el manejo correcto de estos datos también ayudará al funcionamiento correcto del garbage collector.

Sockets:

La interfaz gráfica se maneja con QT. En la ventana del IDE hay una sección donde pide número de puerto y la cantidad de memoria a utilizar en el IDE. El número de puerto es ingresado en el socket del cliente, para que el servidor lo busque en un tiempo determinado. El cliente contiene la interfaz del programa, mientras que el servidor maneja todos los procesos de compilación y manejo de la RAM, donde el cliente muestra luego los resultados.