# Maniuplando archivos de texto con AWK.

## Por que AWK
Imaginemos que tenemos una tarea que involucra archivos de texto, y que es simple, pero larga y tediosa. Por ahora, mis ejemplos pueden ser poco realistas, pero a medida que vemos algunas caracteristicas mas avanzadas de AWK, vamos a ir complicando nuestras tareas tambien.

1. Tenemos un grupo de 500 secuencias de proteina en formato FASTA. Sabemos que 200 de estas secuencias contienen la subsecuencia AAEGGEAAH, necesitamos encontrarlas y ponerlas en un nuevo archivo.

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

Por supuesto, ese no es un programa muy util. Un programa en AWK un poco menos simple, pero mas util tiene la siguiente estructura:

**patron** {**accion**}

Para cada linea de nuestro archivo, AWK evaluara si el **patron** se cumple. En ese caso, realizara la **accion**.

Consideremos el problema del primer ejemplo. Un archivo que contiene una secuencia de aminoacidos en cada linea, y contiene 500 lineas de interes en total. Queremos imprimr las secuencias que contentan la subsecuencia *AAEGGEAAH*. Una solucion probablemente aceptable (aunque no optima), la entrega el siguiente programa en AWK:

`
/AAEGGEAAH/ {print NR, $0}
`

Que ejecutariamos asi:

`
awk '/AAEGGEAAH/ {print NR, $0}' secuencias.fasta
`

En este caso el **patron** es encontrar la secuencia de texto *AAEGGEAAH* en la linea. Si el patron se cumple, la accion es imprimir el numero de linea (NR) y la linea completa $0.

Aca observamos el primer uso de variables. Las variables son "cajitas" con nombre que contienen un valor. 

Cuando AWK ejecuta un programa, lee el archivo en cuestion linea por linea. Para cada linea que lee, asigna el numero de la linea a la variable NR (es decir, la "cajita" NR pasa a contener el numero de la linea) y asigna la linea misma a la variable $0. Esas no son todas las variables que asigna! Ademas, al leer cada linea, la separa en "campos"  separados por espacios (por defecto, mas adelante veremos como cambiar el separador). El primera campo queda guardado en la variable $1, el segundo en la variable $2, el tercero en la variable $3 y asi, tantos campos como tenga la linea en cuestion.

Considerando la informacion del parrafo anterior, es facil crear un programa en AWK para resolver el problema del ejemplo 2. Imaginemos que cada linea del archivo es como la siguiente:

'Apellido Nombre  nota1 nota2 nota3'

El siguiente programa en AWK imprimira solamente las lineas de aquellos estudiantes con promedio menor o igual a 4.0.

`
($4+$5+$6)/3 <= 4.0 {print $0, ($4+$5+$6)/3}
`

**Que hace este programa?**

Para cada linea, analiza si el patron *($4+$5+$6)/3 <= 4.0* se cumple. El patron dice, la suma de los campos 4, 5 y 6 dividida por 3 debe ser menor o igual que 4.0. '<=' es la forma en que "menor o igual" se escribe normalmente en programacion.

Pusto que los apellidos y el nombre ocupan los 3 primeros campos, las variables $4, $5 y $6 contienen la primera, segunda y tercera nota, respectivamente, para cada linea. La suma de las tres variables divididas por 3 no es mas que el promedio de las notas. Si el patron se cumple (es decir, si el promedio de las notas es menor o igual a 4), el programa imprimra dos cosas: $0, es decir, la linea completa, y, ademas, el promedio calculado.

### Variables

Pese a que AWK define ciertas variables, eso no nos limita. En nuestros programas, podemos modificar el valor de variables pre-definidas por AWK, o definir las nuestras propias.








