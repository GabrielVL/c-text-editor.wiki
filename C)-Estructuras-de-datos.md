Interfaz

La interfaz del cliente fue creada con QT. Se divide en 4 partes:
* En la parte de arriba se muestra una pequeña región donde se ingresan 2 cosas: el número de puerto para conectar al server y la cantidad de bytes de memoria a utilizar para guardar variables en el IDE.
* Abajo se encuentra un editor de texto en donde se ingresa el código a compilar. Es la región que más ocupa espacio en el IDE
* A la derecha del editor se encuentra el RAM Live View, en donde se muestra el estado de la memoria RAM de cada línea del editor y lo muestra en pantalla.
* Bajo estos dos cuadros se encuentra el botón Run, que compila el código que está en el editor de texto.
* En el último cuadro se muestra una región con dos pestañas: El standard output, que muestra las llamadas en print que se hayan ingresado al editor después de compilarlo, y el application log, donde muestra todos los errores de sintáxis que hayan en el editor de texto.

La interfaz fue realizada con ayuda de QT creator, ya que tiene una interfaz en donde se pueden arrastrar los diferentes elementos de la interfaz en una ventana para crear el IDE de manera más eficaz.