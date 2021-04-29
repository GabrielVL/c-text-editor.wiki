El objetivo del proyecto es crear un IDE para el pseudo lenguaje C!. Este contiene las siguientes secciones:

* Editor de texto: Región del IDE donde se ingresa el código. Se ejecuta al presionar el botón Run. El usuario puede detener la ejecución o avanzar línea por línea.
* Stdout: Sección bajo el editor que cumple la función de standart output. Imprime el resultado de print.
* Application Log: Muestra cualquier error interno o llamada al servidor de memoria.
* RAM Live View: Aquí se logra observar el estado de la RAM en cada línea respectiva del programa cuando se ejecuta. Muestra la dirección de memora, valor, etiquera y conteo de referencias de cada línea.

El subconjunto del lenguaje maneja los tipos de datos int, long, char, float, double struct y reference. El tipo struct creacopias de las referencias y reference crea una copia de las direcciones. Ninguno de estos copia el dato.

Todos los tipos excepto el reference soportan la operación getAddr que retorna un tipo reference. Los reference soportan el operador getValue que retorna el valor apuntado por la referencia. También soporta la definición de un scope mediante {}, que permite definir la visibilidad de las variables.

El manejo de memorita se implementa a traves de un servidor en donde se realiza un malloc de la cantidad de memoria que se desea utilizar. Este servidor escucha peticiones del IDE de C! en formato JSON. La memoria en el servidor es manejada automáticamente, además de solicitar el conteo de referecias para eliminar espacios no referenciados con el garbage collector.