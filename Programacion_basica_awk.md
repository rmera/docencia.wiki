# Maniuplando archivos de texto con AWK.

Esta pagina puede parecer un poco larga, pero no lo es tanto si consideran lo que van a aprender. Es un lenguaje de programacion, especialmente disenado para automatizar una de las tareas mas comunes (y tediosas) a los que todos (no solamente los cientificos) nos enfrentamos: Manipular archivos de texto. Aca vamos a ver solamente algunas caracteristicas basicas AWK, pero suficientes para escribir programas utiles.

Por ahora, mis ejemplos pueden ser poco realistas, pero a medida que vemos algunas caracteristicas mas avanzadas de AWK, vamos a ser capaces de enfrentar problemas "del mundo real". Veamos las siguientes situaciones de ejemplos:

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

**patron1** {**accion1**};**patron2** {**accion2**} 


Para cada linea de nuestro archivo, AWK evaluara si el **patron1** se cumple. En ese caso, realizara la **accion1**. Luego, AWK evaluara si **patron2** se cumple. En ese caso, realizara **accion2** Podemos definir tantos pares accion - patron como queramos. Tambien podemos definir una accion vacia, sin patron, como en el ejemplo anteiror (en el que todo el programa es la accion '{print}'. Una accion sin patron se realiza en todas las lineas.

Consideremos el problema del primer ejemplo. Un archivo que contiene una secuencia de aminoacidos en cada linea, y contiene 500 lineas de interes en total. Queremos imprimr las secuencias que contentan la subsecuencia *AAEGGEAAH*. Una solucion probablemente aceptable (aunque no optima), la entrega el siguiente programa en AWK:

`
/AAEGGEAAH/ {print NR, $0}
`

Que ejecutariamos asi:

`
awk '/AAEGGEAAH/ {print NR, $0}' secuencias.fasta
`

En este caso el **patron** es encontrar la secuencia de texto *AAEGGEAAH* en la linea (las barras inclinadas al rededor de un texto indican que el patron es cierto si el texto se encuentra en la linea). Si el patron se cumple, la accion es imprimir el numero de linea (NR) y la linea completa $0.

Aca observamos el primer uso de variables. Las variables son "cajitas" con nombre que contienen un valor. 

Cuando AWK ejecuta un programa, lee el archivo en cuestion linea por linea. Para cada linea que lee, asigna el numero de la linea a la variable NR (es decir, la "cajita" NR pasa a contener el numero de la linea) y asigna la linea misma a la variable $0. Esas no son todas las variables que asigna! Ademas, al leer cada linea, la separa en "campos"  separados por espacios (por defecto, mas adelante veremos como cambiar el separador). El primera campo queda guardado en la variable $1, el segundo en la variable $2, el tercero en la variable $3 y asi, tantos campos como tenga la linea en cuestion.

Considerando la informacion del parrafo anterior, es facil crear un programa en AWK para resolver el problema del ejemplo 2. Imaginemos que cada linea del archivo es como la siguiente:

'Apellido Nombre  nota1 nota2 nota3'

El siguiente programa en AWK imprimira solamente las lineas de aquellos estudiantes con promedio menor o igual a 4.0.

`
awk '($4+$5+$6)/3 <= 4.0 {print $0, ($4+$5+$6)/3}' notas.dat
`

Notese que incluyo el comando completo. El programa *per se* es solamente la parte entre comillas.

**Que hace este programa?**

Para cada linea, analiza si el patron *($4+$5+$6)/3 <= 4.0* se cumple. El patron dice, la suma de los campos 4, 5 y 6 dividida por 3 debe ser menor o igual que 4.0. '<=' es la forma en que "menor o igual" se escribe normalmente en programacion.

Pusto que los apellidos y el nombre ocupan los 3 primeros campos, las variables $4, $5 y $6 contienen la primera, segunda y tercera nota, respectivamente, para cada linea. La suma de las tres variables divididas por 3 no es mas que el promedio de las notas. Si el patron se cumple (es decir, si el promedio de las notas es menor o igual a 4), el programa imprimra dos cosas: $0, es decir, la linea completa, y, ademas, el promedio calculado.

### Variables

Pese a que AWK define ciertas variables, eso no nos limita. En nuestros programas, podemos modificar el valor de variables pre-definidas por AWK, o definir las nuestras propias.

Recuerdan que dijimos que la solucion al problema 1 que planteamos antes no era optima? La razon es que imprime el numero de la linea en el archivo inicial, y luego la secuencia, pero no imprime la informacion de la secuencia en formato FASTA. En el formato FASTA, cada secuencia se anota (basicamente) de esta forma:

```
>informacion de la secuencia
AFFLWHHEIFHASQYCLGGGHEDRP
```

(por supuesto, para las proteinas, las secuencias tienden a ser mas largas).
Nuestro programa anterior en awk no escribia la primera linea, la que comienza en ">". Escribamos un programa, algo mas complejo, que si lo hace:

```
awk '/AAEGGEAAH/ {print ANTERIOR,"\n", $0}; {ANTERIOR=$0}' secuencias.fasta
```

Es un poco dificil descifrar lo que hace este programa, porque involucra algo nuevo: Una variable definida por nosotros, que no estaba pre-definida por AWK. (ademas, este es el primer programa en el que definimos mas de una accion!)

OK, veaoms el programa. Tiene dos patrones. El primero es */AAEGGEAAH/* Como vimos, las barras "/" al rededor del texto indican que el patron se cumple si la linea actual contiene ese texto. En ese caso, el programa va a imprimir dos cosas: Primero, una variable llamada "ANTERIOR", luego el texto "\n" y finalmente, la linea actual ($0).  

El texto "\n" no es mas que el boton  **enter** o cambio de linea. 

Que valor contiene la variable ANTERIOR?. Esa variable la definimos en la siguiente accion. La siguiente accion no tiene ningun patron, por lo que se ejecuta para todas las lineas. Lo unico que hace es definir la variable ANTERIOR como el texto de la linea actual. 

Aca biene lo complicado. AWK ejecuta las acciones en el orden que nosotros se las damos. Ppor lo que si analiza un archivo que tiene este texto:

```
>primera 
 AAAAGRTYAAEGGEAAHHHEG
```

En la primera linea, el patron */AAEGGEAAH/* no se cumple, por lo que AWK **no** realiza la accion {print ANTERIOR,"\n", $0}. Sin embargo, la siguiente accion no tiene patron asociado, por lo que se realiza siempre. Esto significa que desde ahora, la variable ANTERIOR tiene el siguiente valor: ">primera" (el contenido de la line actual). 

En la segunda linea, el patron  */AAEGGEAAH/* *si* se cumple, por lo que AWK realiza la accion:

```
{print ANTERIOR,"\n", $0}
```

Que valor tiene ANTERIOR? El ultimo que le asignamos, es decir ">primera", por lo que awk imprime ">primera", cambio de linea, y la linea actual. Es decir, AWK imprime:

```
>primera 
 AAAAGRTYAAEGGEAAHHHEG
```

Una vez que esta accion se ejecuta, se vuelve a ejecutar la accion *ANTERIOR=$0*, por lo que el valor de ANTERIOR cambia, y pasa a ser "AAAAGRTYAAEGGEAAHHHEG". Eso no importa, porque ya no vamos a imprimrla por ahora.

El tema de las variables es un poco complejo. Piensenlo un rato.

### Patrones especiales

Como vimos, los proramas (simples) en AWK son conjuntos de pares patron-accion. En cada linea del archivo que estamos procesando, se analiza se el patron se cumple. Si es que esto es asi, la accion se ejecuta.

Existen algunos patrones especiales. Vamos a ver dos:

#### BEGIN
BEGIN es un patron que se cumple al principio del archivo, antes de leer la primera linea. Es util para realizar acciones que queremos ejecutar solamente una vez, al comienzo.
Por ejemplo, en el problema 2, en el que procesamos un archivo con notas para aislar solamente a los estudiantes con promedio menor o igual a 4. Podemos agregar el patron BEGIN al programa para ponerle un titulo al nuevo archivo que vamos a generar:

`
awk 'BEGIN {print "Estudiantes que requieren apoyo especial\n" } ($4+$5+$6)/3 <= 4.0 {print $0, ($4+$5+$6)/3}' notas.dat
`

La accion despues de BEGIN solamente se ejecutara una vez, al inicio. 

#### END
END es un patron similar a BEGIN, pero que se cumple al terminar el archivo, despues de leer la ultima linea.

### Cambiando de separador, y otras variables pre-definidas.

Que ocurre si los distintos campos de nuestro archivo de texto no estan separados por espacios?
Por ejemplo, en nuestro problema 2, en lugar de espacios, podriams tener los nombres y notas separados por comas. En ese caso, cada linea del archivo seria:

nomber,apellido,nota1,nota2,nota3

No hay problema! Solamente necesitamos cambiarla variable "FS" (*field separator*, separador de campos) que por defecto es " " por ",". Esto lo podemos hacer al inicio del archivo, cuando se cumple el patron BEGIN. Un programa modificado para resolver elproblema 2 en un archivo separado por comas seria:

```
awk 'BEGIN {FS=","};($4+$5+$6)/3 <= 4.0 {print $0, ($4+$5+$6)/3}' notas_coma.dat
```

Otras variables pre-definidas interesantes:

* NF (*number of fields*, numero de campos) contiene el numero de campos en la linea actual
* NR (*number of records*, numero de registros) contiene el numero de lineas leidas hasta ahora


### Funciones

Una funcion es similar a una funcion matematica. Es una entidad (o sea, "algo") a lo que le entregamos un valor, y nos devuelve otro. En el caso de los programas computacionales, una funcion, ademas de devolver un valor (o, en vez de devolver un valor) puede llevar a cabo una accion.

En AWK podemos definir nuestras propias funciones, o usar funciones pre-definidas. En este tutorial no voy a hablar sobre definir fuciones, y solamente voy a tratar una funcion pre-definida que me parece importante.

* gsub("texto-a-buscar","texto-a-reemplazar")

Esta funcion reemplaza todas las occurrencias del texto "texto-a-buscar" en $0 (la linea actual) por "texto-a-reemplazar". Es basicamente el "buscar y reemplazar" de AWK.   Como vamos a ver en la seccion siguiente, puede hacer bastante mas cosas que lo que normalmente se hace con "buscar y reemplazar". Por ahora, veamos un ejemplo simple.

Imaginemos que, en nuestro ejemplo de las notas, en lugar de nuestra tarea anterior, queremos agregar un asterisco (*) al principio de las lineas que correspondan a estudiantes de apellido "Alvarez". El codigo seria el siguiente:

```
awk '{gsub("Alvarez","*Alvarez")}; {print}' notas.dat
```

## Proceso avanzado de texto.

Tengo que confesarles algo. En el ejemplo:

```
/AAEGGEAAH/ {print NR, $0}
```

Les dije que el patron encerrado en "/" se cumplia si el texto encerrado entre las dos "/" estaba en la linea.
esto no es exactaente cierto.  La razon es que no necesariamente tenemos que poner el texto *exacto* que queremos ver si se encuentra en la linea! Podemos utilizar "patrones" que calzan con varios textos distintos. Por ejemplo:

* Podemos buscar si la linea contine un texto que contenga "@" despues un texto cualquier, y terminara en .cl (ese patron se cumliria en todas las lineas que contuvieran direcciones de e-mail en servidores chilenos (como usach.cl, uchile.cl).

* Podemos buscar si la linea contiene los caracteres "+56" y 9 digitos seguidos mas (este patron se cumpliria en lineas que contuvieran numeros telefonicos chilenos.

* Podemos buscar si la linea contiene una secuencia de los siguientes aminoacidos: Dos Histidinas, una glicina o bien una alanina y tres cisteinas.  Ese patron se cumpliria en lineas que contuvieran las secuencias "HHACCC" o "HHGCCC".

Como se hace esto? Utilizando expresiones regulares. El uso basico de expresiones regulares (que es todo lo que uno generalmente necesita) es bastante sencillo, y muchas veces resulta util. Ademas de AWK, pueden usarse para buscar texto en algunos editores (Geany, un editor gratuito que funciona en Windows, Linux y MacOS, por ejemplo) y en varios otros lenguajes y herramientas.

Si bien es sencillo, prefiero ponerlo en su propia pagina, para que esta no quede tan larga.

### [Continuar leyendo sobre expresiones regulares](https://github.com/rmera/docencia/wiki/Awk_expresiones_regulares)


### Aplicaciones de Expresiones regulares en AWK [\*](#regex-awk)

#### Eliminando correos electronicos de un documento (o de varios documentos!)

Imaginemos que tenemos un documento con informacion de, digamos, 500 personas cada uno, que debe subirse a internet. En general, para evitar el spam, es buena idea no poner direcciones de correo electronico en internet, salvo que sea estrictamente necesario. Necesario. Utilicemos la funcion **gsub** para eliminar las direcciones e correo de los distintos archivos. Una expresion regular que deberia funcionar es:

```
.+@.+\.[]{1-3}
```

Como toda buena expresion regular, se ve incomprensible, pero en realidad no lo es tanto. Si recuerdan, el punto simboliza cualquier caracter. El signo + que lo sigue, indica que este caracter (cualquier) debe repetirse al menos una vez (aunque pocos, hay nombre de usuario de email con solo una letra!). Despues de esta parte, que corresponde al nombre de usuario, debe venir un signo "@". Finalmente, nuevamente cualquier caracter 1 o mas veces (notese que .+ significa "cualquier caracter" "lo anterior se repite 1 o mas veces", es decir, no necesariamente es el mismo caracter el que tiene que repetirse varias veces). Finalmente, tenemos un punto (precedido de "\\" para indicar que nos referimos al caracter ".", y no a "cualquier caracter") seguido de tres caracteres cualquiera.

Esta expresion regular es aceptable para detectar direcciones de email, pero tiene algunos problemas. 

1. Acepta cualquier combinacion de caracteres como nombre de usuario. Que yo sepa, los nombres de usuario solo pueden contener letras, numeros, puntos y guiones ("-" y "_").
2. Lo mismo para el servidor (lo que viene detras de la arroba) y las tres letras finales.

Usemos la expresion regular junto con **gsub()** para buscar y reemplazar correos en un archivo:

```
awk '{gsub(".+@.+\.[]{1-3}","RETIRADO")}{print $0}' archivo1.txt archivo2.txt archivo3.txt
```

Ese programa reemplaza direcciones de correos por la palabra "RETIRADO" en todas las lineas (debido a las limitaciones de la regex que comentamos, es posible que reemplace texto que no corresponde realmente a una direccion de correo). 


## Recursos adicionales
Lamentablemente, estos libros estan (o, al menos, yo los encontre) solamente en ingles.

* [El principal libro sobre AWK, por sus creadores](https://9p.io/cm/cs/awkbook/index.html)
* [Otro buen libro (o, eso entiendo) y gratuito](https://www.gnu.org/software/gawk/manual)
* [Otro libro gratuito (ignoro que tan bueno es)](https://en.wikibooks.org/wiki/AWK)