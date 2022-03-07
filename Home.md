# Justificación Unidad 2: Evaluación 1


## Función GetArray():
![](https://github.com/jfUPB/sc2022-10-u2-e1-headjuancho/blob/master/Imagenes/Screen%20Shot%202022-03-06%20at%208.16.51%20PM.png)

se empezó declarando un arreglo de caracteres de tamaño arbitrario, en este se almacena el input del teclado del usuario con "**fgets()**".
Se declara posteriormente un entero en el que almacenaremos la conversión de caracteres a entero con "**sscanf()**".

tras la conversión, se define el atributo "**size**" del struct que recibe la función. a este se le da el valor numérico resultante de la conversión; el tamaño del arreglo.

se crea  un arreglo de enteros, este del tamaño establecido en la variable "**size**" 

se procede a crear el arreglo de enteros correspondiente a **parr.pdata** (atributo del struct) en el heap. a este se le dio la cantidad de memoria correspondiente al tamaño de memoria de un entero multiplicado por el tamaño del arreglo. 

en ciclo for estamos esencialmente realizando un bucle de conversiones de input del usuario: almacenando los caracteres que se ingresan por el teclado en el arreglo "**contenido**" usando "**fgets()**" y posteriormente almacenando el resultado de la conversión realizada con "**sscanf()**" en la variable "**conversion**". tras estos dos pasos, añadimos el resultado de la conversión al arreglo, y se repite el ciclo.


## Función arrayCommon():
![](https://github.com/jfUPB/sc2022-10-u2-e1-headjuancho/blob/master/Imagenes/Screen%20Shot%202022-03-06%20at%208.23.26%20PM.png)

empezamos nuestra ejecución estableciendo el tamaño del arreglo de salida en cero (arrOut.size), este por defecto está en -1, sin embargo, tenerle en cero nos servirá para que al final de la ejecución, tengamos el tamaño exacto del arreglo de salida sin necesidad de instancias nuevas variables.

designamos un tamaño de memoria arbitrario al al arreglo que se almacena en "arrOut.pdata", en este caso, de 40. (se crea en el heap).

se crea un arreglo de tamaño mayor a los dos arreglos de entrada en el que almacenaremos los elementos repetidos en los arreglos a comparar, en este caso, le llamamos comunes.

con el ciclo for, religamos los siuientes pasos:
1. comparamos un elemento en arrIn1 con todos los elementos de arrIn2;
2. si encontramos un elemento en común, procedemos al tercer ciclo for, en el que hacemos lo siguiente:
> * comparamos el elemento repetido con todos los elementos ya presentes en el arreglo comunes, para verificar si ya existe un elemento igual
> * de ser este el caso, damos el valor de 1 a una variable bool improvisada. (llamada de forma muy original, "bool")
> * tras salir de este ciclo de comparación, verificamos que la condición (el valor de "bool") sea diferente de cero (que sea falsa, enserio porque c no puede tener booleanas eso no fue divertido de descubrir)
> * si es falsa, se añade el elemento repetido al arreglo de salida, y se aumenta el atributo arrOut.size en una unidad, para posteriormente repetir el ciclo.



 














