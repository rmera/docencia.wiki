# El arbol de directorios (carpetas) 

El árbol de directorios (carpetas, si se quiere)  UNIX es relativamente estándar, uno puede esperar que a grandes rasgos se mantenga no solo en las distintas distribuciones de Linux, si no también en otros UNIX.
El directorio raiz se llama “/”, todos los otros directorios son sub-directorios de este. Si un directorio A es subdirectorio de un directorio B se dice que B es el padre de A. En UNIX, el simbolo / se usa para el directorio raiz y ademas para separar nombres de directorios, por ejemplo: /home/bin, el directorio bin es un subdirectorio de home, que es un subdirectorio del
Raiz (“/”). 

## Algunos directorios importantes.

* /home Aca estan los directorios personales o de trabajo de los usuarios

* /etc Donde se encuentran los archivos de configuración

* /usr contiene archivos que no son del sistema mismo sino para ser utilizados por los usuarios.

* /dev contiene archivos que representan al hardware presente en el computador

* /proc contiene archivos relacionados con el kernel: El kernel escribe información que podemos consultar en archivos de este directorio, y, en algunos casos, lee información que podemos escribir ahi.

# Usuarios y permisos

UNIX es un sistema multiusuario, lo que significa que varias personas pueden conectarse al computador a la vez, y cada uno tiene su propio directorio y tal vez programas que otros usuarios no pueden leer o modificar.  Cada archivo en UNIX tiene un propietario y “permisos” de lectura, escritura y ejecución.  Cada usuario decide quien puede leer, escribir en (incluyendo borrar) o ejecutar sus archivos. Este sistema de usuarios y permisos es critico en la prevencion de ataques e infecciones por virus informaticos

Una excepción es el usuario “root” (Administrador del sistema) que siempre puede leer, escribir en o ejecutar cualquier archivo. Root puede cambiar el permiso e incluso el propietario de cualquier archivo.

# Entorno grafico

El entorno grafico de Linux (y la mayoría de los sistemas UNIX) está basado en lo que se conoce como “X Window” (hoy en dia, Linux ha compenzado a reemplazar X Window por otros sistemas). Sobre esas librerías funcionan gestores de ventanas y entornos de escritorio que nos proporcionan experiencias de usuario similares a las que encontramos en Windows o MacOS (incidentalmente, MacOS es un sistema UNIX derivado de FreeBSD, aunque usa su propio sistema para entorno gráfico en lugar de X). Algunos entornos disponibles en Linux son Gnome, KDE, XFCE y LXDE. 

# Uso de la interfaz de linea de comandos (CLI) (tambien llamda terminal, o, shell)

## Uso basico

### Que es la iterfaz de linea de comandos (CLI).

La interfaz de linea de comandos es una forma no-grafica de comunicarse con el sistema operativo. Esto significa que en la CLI escribimos comandos que llevan a cabo las funciones que necesitamos.
	
### Shells  (bash, csh, zsh, fish, ksh)

La shell es el programa que recibe comandos del usuario y los transmite al sistema (osea, para nuestros propositos shell es lo mismo que CLI). Hay varios tipos de shells con diferencias menores entre ellas. Hay shells antiguas/tradicionales como bourne shell, (sh), csh, ksh, la semi-moderna GNU bash (bourne again shell) y las más nuevas zsh y fish. En linux, bash es lejos la más usada y la que discutimos en este curso.

### Comandos, programas, argumentos. Entrada, salida y error estandar.

Cuando se ingresa un comando en la shell, lo que realmente se hace es pedirle a la shell que ejecute el programa cuyo nombre es el comando ingresado  (recordar que en unix cada programa hace un trabajo, y lo hace bien, la shell no hace nada más que comunicar al usuario con el SO).  Los comandos/programas que se ingresan muchas veces aceptan o requieren argumentos y/u opciones. Por ejemplo, el comando mkdir crea un directorio, requiere como argumento el nombre del directorio a crear. El programa/comando ls muestra los contenidos de un directorio, acepta argumentos que determinan el formato en los que se muestran.

Los programas comúnmente muestran información, y, a veces, requieren información. Por defecto, cuando un programa “escribe” información, lo hace en la llamada “salida estándar” (standard output, stdout) que normalmente es el monitor. Adicionalmente, los errores que un programa imprima se imprimirán en el “estándar de errores” (stderr), normalmente también el monitor. Cuando un programa requiere información (input) la toma comúnmente de la entrada estandar, (standard input, stdin) que suele corresponder al teclado.  Es posible modificar de donde lee y a donde escribe información un programa, como se verá más adelante.


Aqui una [lista de comandos basicos](https://github.com/rmera/docencia/wiki/comandos_Linux#comandos-basicos)

## Uso intermedio

### Redirigiendo input y output.

El comportamiento normal de un programa de UNIX es escribir en stdout. Sin embargo es posible redirigir ese flujo de información a un archivo, usando los operadores \> y \>\>.
Por ejemplo, el comando  

* ls \> archivo.txt  

redirige la salida de ls al archivo archivo.txt. Es decir, en lugar de mostrar el contenido del directorio actual en pantalla, escribirá estos contenidos al archivo.  Si se usa el operador >, se crea un nuevo archivo y cualquier archivo anterior con el mismo nombre se borra. Si se usa el operador >>, y existe un archivo anterior con el mismo nombre, el flujo se agrega al final de lo que ya habia en el archivo (de no existir un archivo con ese nombre se crea un archivo nuevo).

Si se utiliza

* ls 2\> *archivo.txt* 

la salida estandar no sera redirigida, pero el error estandar se redirigira a archivo.txt. Considere un comando que espera imprima un gran numero de errores que Ud. puede ignorar, pero que dificultan la lectura de la salida del programa. En ese caso es posible escribir: “ 

* *programa* 2\> /dev/null

con lo que el error del programa sera redirigido al archivo /dev/null. /dev/null es un archivo falso que ignora todo lo que se escribe en el, por lo que solamente la salida del programa aparecera en pantalla, mientras que los errores seran ignorados.

El operador \< es equivalente, pero redirige la entrada estándar.  Si un programa requiere información (aparte de las opciones y argumentos) de la entrada estandar,  uno puede entregar el contenido de un archivo en lugar de escribir esa información, de la manera siguiente:

* *comando* \< *archivo.txt*

 
### Pipelines o tuberias

Las pipelines o tuberías son otra forma de redirigir input/output. En este caso, lo que hacemos es comunicar dos programas, de forma que la salida de uno sea la entrada del otro. Por ejemplo, el comando ls muestra el contenido de un directorio. Que ocurre si el directorio contiene demasiados archivos como para que quepan en la pantalla? Una opción es redirigir la salida de ls a un programa que nos permita ver el texto de manera más simple, como el comando less. Esto se hace con una tubería que “conecta” ambos programas. El simbolo de tubería o pipeline es “|”

```
ls | less  
```

como no le estamos entregando argumentos a less, mostrara lo que venga por la entrada estándar. Mediante la tubería, reemplazamos la entrada estandar que entregamos a less por la salida de ls. 

```
ls | wc 
```
 

Nos entregará el número de palabras en la salida de ls, que (si cada directorio tiene una palabra) equivaldrá al número de directorios.


* cat *archivo1 archivo2 archivo3* | wc 

contará las palabras totales en los tres archivos dados a cat.

Esta es una manera común de combinar programas en UNIX (recordar que cada programa debería hacer una sola cosa cosa, y hacerla bien bien, por lo que combinarlos es importante) Por esta razón, todo programa escrito para UNIX que reciba información debería poder recibir input desde la entrada estándar si es que no recibe una entrada como argumento, y debería escribir a la salida estándar. 


### Ejecutando programas en el "fondo" (background)

Un simbolo de la shell que puede ser útil es “&” que sirve para ejecutar un programa en el “fondo” (background). Normalmente, la shell se congela mientras ejecutamos un programa, y no podemos escribir otro comando hasta que la ejecución termina. Esto puede evitarse usando &, lo que puede ser útil para programas que demoran en ejecutarse, como un cálculo de mecanica cuántica.


### Variables de la shell (incluye PATH, HOME)	el archivo .bashrc

Como hemos visto, la shell proporciona varias herramientas para facilitar nuestro trabajo (tuberias, redireccion). Otra herramienta importante son las variables de la shell. Una variable  es un espacio en la memoria ligado a un nombre (el nombre de la variable) que contiene un valor.  Por convencion, los nombres de variables de shell se escriben con mayusculas. Por ejemplo:  

```
export NUMERO=42  
```

crea una variable llamada NUMERO que contiene el valor 42.  Si escribimos el signo dolar antes del nombre de una variable, la shell sustituira el nombre (y el signo dolar) por el valor de la variable. 

En el siguiente ejemplo:   

```
export FILE=archivo.txt
less $FILE

```

El comando less nos mostrara el contenido de archivo.txt.
El comando “export” no es necesario para definir una variable, uno podria simplemente hacer

```
FILE= *archivo.txt*
```
Sin embargo, export permite que cualquier programa lanzado desde la shell tenga acceso a la variable. Esto es muchas veces necesario y es aconsejable siempre usar “export” salvo que 
se quiera expresamente lograr el efecto contrario.

Hay varias variables pre-definidas por la shell, varias de ellas usadas internamente por ella.
La mas importante es PATH. PATH contiene un conjunto de directorios, separados por “:” donde la shell busca un programa con el nombre del comando que el usuario introduzca para ejecutarlo. Cuando ejecutamos ls, la shell busca en los directorios de la variable PATH un programa con ese nombre, y lo ejecuta (los programas basicos del sistema como ls estan en el directorio /bin).

Podemos ver el contenido de la variable PATH haciendo:

``` 
echo $PATH
```

Normalmente este comando imprimira algo como:

```
/bin:/usr/bin:/usr/local/bin:/opt/bin
```

Si queremos ejecutar un programa que no esta en el PATH, tenemos que entregar su ubicación:

* */directorio/subdirectorio/programa*

O si esta en nuestro directorio actual:

* ./*programa*

Es posible modificar las variables de la shell editando el archivo *.bashrc* que se encuentra en nuestro directorio home (normalmente /home/*nombredeusuario*)
Para agregar un directorio nuevo a PATH (por ejemplo, /home/rmera/bin) escribiriamos en .bashrc lo siguiente:

export PATH=$PATH:/home/rmera/bin

Una vez escrito esto y guardado (salvado, saved) el archivo, los cambios no se observaran hasta que iniciemos una nueva shell (puesto que la shell lee .bashrc al iniciarse). Una manera de hacer que la shell lea (ejectute) un archivo es utilizando:

* source *archivo*

por lo que ingresando el comando 

```
source ~/.bashrc 
```

se actualizará la variable PATH.

Otra variable predefinida de la shell es HOME, que contiene el directorio home del usuario.


Aqui una [lista de comandos intermedios](https://github.com/rmera/docencia/wiki/comandos_Linux#comandos-intermedios)



### El editor de texto Nano

Nano es un editor de texto simple para UNIX. Esta presente en casi todas las instalaciones, por lo que es bueno tener una idea minima de como usarlo (podria ser el unico editor disponible).

Para comenzar a editar un archivo el comando es:

* nano *archivo*

Una vez en el editor, es posible cerrar el editor, sin guardar los cambios realizados al archivo, presionando las teclas “control” (ctlr) y “x” a la vez (ctrl+x) (el editor pedira confirmar si se desean guardar los cambios). Para guardar los cambios realizados a un archivo (sin salir del editor)  se usa la combinacion ctrl+o.



### El navegador web de texto lynx.

Hay varios motivos por los que podriamos querer navegar la web desde la CLI (en lugar de usar un navegador grafico como Mozilla Firefox o Google Chrome).  Algunos serian que el entorno grafico no estuviera disponible en el computador, o que no quisieramos iniciar una sesion grafica solo para una busqueda breve.

lynx permite navegar por internet desde la CLI. Desde luego, no es posible ver imagenes ni el formato del texto, pero en varios casos el texto plano es suficiente. Para iniciarlo:

* lynx   *http://www.direcciondeinternet.com*

Puede manejarse la navegacion con las flechas hacia arriba y abajo (que saltaran de link a link).
Con la flecha hacia la derecha se sigue el link donde el cursor esta actualmente.




### El gestor de archivos Midnight Commander

Midnight Commander, o MC, es un gestor de archivos de dos paneles, similar al antiguo Norton Commander para MS-DOS o a varios programas equivalentes. MC es muy versatil, y puede utilizarse remotamente (osea, via ssh). Aca vemos las funciones basicas. Mi recomendacion es que MC siempre este instalado en todos los computadores con Linux, puesto que hace que el uso de la CLI/shell sea mucho mas simple y comodo.

Al ingresar a MC (con el comando “mc”) por primera vez, lo primero es presionar F9 y utilizar las flechas hacia el lado para seleccionar la opcion “options”. Con la flecha hacia abajo ir a la tercera opcion “Panel options”, presionar “enter”, usar las flechas hacia abajo para llegar a la opcion “Lynx-like motion” y presionar la barra espaciadora para que la opcion quede marcada. Seguir presionando la flecha hacia abajo hasta llegar a “Ok”, y presionar enter. Esta configuracion facilita el uso del programa.

El uso de MC es simple.  El programa presenta dos paneles, cada uno muestra el contenido de un directorio (pueden mostrar cada uno un directorio distinto, o ambos el mismo directorio) Para cambiar el cursor de un panel a otro presione la tecla **Tab**.  Para moverse por el panel use las flechas hacia arriba y abajo. Cuando el cursor este en un directorio, puede presionar la flecha a la derecha para entrar en el. Con la flecha a la izquierda se va al directorio padre del actual.

#### Algunas teclas y combinaciones utiles para MC

* F5   Copia el archivo (o directorio) donde esta el cursor al directorio del otro panel, con F6 el archivo se mueve al directorio del otro panel. Con F8 se borra el archivo o directorio donde esta el cursor. Pueden copiarse/moverse/borrarse varios archivos a la vez si los selecciona previamente presionando “insert” cuando el cursor esta sobre el archivo.

* F3 Muestra el contenido de le archivo donde esta el curso.

* F4 se usa el editor incluido en MC para editar el archivo donde esta el cursor.  

* F9 Accede a las opciones. 

* F10 se sale de MC (quit).

* Alt+i (presionar la tecla Alt y, sin soltarla, presionar "i") se cambia el otro panel al mismo directorio del panel donde esta el cursor.

* Ctrl+o Cambia a una shell normal para ingresar comandos. Utilizando la misma combinacion nuevamente, vuelve al modo normal de MC. 

* Alt+enter. Ecribe automaticamente en la shell el nombre del archivo o directorio donde esta el cursor (util para ejecutar un comando en un archivo de nombre largo).


Las opciones accesibles con F9 permiten flitrar archivos (por ejemplo mostrar solo archivos que terminen en .pdf)
conectarse a otro computador con uno de los dos paneles, etc.  Archivos comprimidos como tgz, tbz o zip pueden verse ingresando en ellos como si fueran un directorio. Posteriormente uno puede copiar los contenidos al directorio del otro panel.

Lamentablemente, muchos adminisitradores de sistemas no instalan MC en sus maquinas, 
por lo que puede o no estar disponible en un computador dado. Siempre es posible intentar convencer al administrador de que lo instale :-)





##
Copyright (c) Raul Mera A.

**Todo el contenido de esta wiki está bajo una [Licencia Creative Commons Atribución-CompartirIgual 4.0 Internacional](https://creativecommons.org/licenses/by-sa/4.0/)**

