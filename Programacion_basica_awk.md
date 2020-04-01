# Maniuplando archivos de texto con AWK.

##Por que AWK
Imaginemos que tenemos una tarea que involucra archivos de texto, y que es simple, pero larga y tediosa. Por ahora, mis ejemplos pueden ser poco realistas, pero a medida que vemos algunas caracteristicas mas avanzadas de AWK, vamos a ir complicando nuestras tareas tambien.

1. Tenemos un grupo de 500 secuencias de proteina en formato FASTA, dividiadas en bloques de 10 aminoacidos. Sabemos que 200 de estas secuencias contienen la subsecuencia AAEGGEAAH, necesitamos encontrarlas y ponerlas en un nuevo archivo.

2. En nuestra labor docente, tenemos las notas de 3 pruebas para 100 estudiantes, con sus respectivos nombres, en un archivo de texto separado por espacios. Queremos saber quienes de ellos tienen promedio menor o igual a 4, para tratar de determinar por que tienen problemas en el curso.

3. Tenemos las coordenadas de una molecula en formato PDB (protein data bank), las queremos en el formato XYZ (utilizado por programas de mecanica cuantica).


En estos tres problemas, necesitamos extraer informacion de archivos de texto, en los que cada linea esta dividida en "campos" Por ejemplo. Cada linea del ejemplo 2 tiene varios "campos": nombre, apellido, nota 1, nota 2 y nota 3, separados por espacios.

AWK es un lenguaje de programacion pensado especialmente para este tipo de trabajos. Si bien puede utilizarse para distintas cosas, los programas escritos en AWK que solucionan problemas como los de los ejemplos suelen ser muy breves, a veces, una sola linea de codigo.

Para aquellos de Uds. que tengan Linux instalado en sus computadoras, AWK viene de seguro como parte del sistema. Aunque no estoy completamente seguro, creo que ese es tambien el caso para los usuarios de MacOS. Los usuarios de Windows deberan descargar una version compatible (el software es "libre" y gratuito, por lo que no deberia ser dificil de encontrar).

## El lenguaje

En el caso mas simple, un programa en AWK no es mas que un comando que se ejecuta para cada linea de un archivo. 

El siguiente programa:

`{print}`

Imprimira todas las lineas del archivo en cuestion. Para lograr que AWK ejecute nuestro programa, "llamamos" al interprete con el comando "awk", seguido del programa (o del archivo que contiene al programa) y del nombre del archivo a procesar. Si nuestro archivo se llama archivo.txt, el comando completo seria:

`awk '{print}' archivo.txt`





