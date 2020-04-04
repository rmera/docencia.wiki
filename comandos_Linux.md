## Convenciones

El formato que usamos en esta guia es:

comando  [-*opcion1* -*opcion2*]   *argumento1* *argumento2* ...  

En general las opciones pueden escribirse también:   comando -opcion1opcion2.  Los corchetes se usan para delimitar opciones, pero no deben incluirse al escribir el comando. El texto en cursiva representa algo que debe reemplazarse por texto según el requerimiento del usuario. A veces se usan puntos suspensivos para indicar que es posible agregar más argumentos del mismo tipo. Solamente se entregan las opciones comunmente usadas (segun el subjetivo criterio del autor).

En varios casos, se puede utilizar “comodines” en argumentos para comandos. Estos comodines representan varios caracteres a la vez y permiten ejecutar el comando en varios argumentos a la vez. Los principales comodines son “\*”: cualquier caracter, cualquier numero de veces y “?”: Cualquier carácter, una vez.


## Comandos basicos

####	man *comando*   

Muestra una ayuda (manual) para el comando especificado. Normalmente la guía mostrada es bastante extensa e incluye todas las opciones del comando.
Para salir de la ayuda basta presionar la tecla “q”.

#### halt    

Apaga el computador (solo el administrador de sistema, o root, puede usar este comando)

#### ls  [-l -a -t]  

Lista los contenidos de un directorio. -l entrega un formato largo, con información adicional, -a muestra también los archivos ocultos (cualquier archivo cuyo nombre comience con un punto) y -t ordena los archivos en orden de modificación (los más nuevos primero)

#### cd  *directorio*   

Cambia nuestro directorio actual al directorio especificado. El nombre “.” equivale al directorio actual (el comando no hace nada), el nombre “..” equivale al directorio padre del actual, el nombre “~” es nuestro directorio “home” o de trabajo. Si no se entrega argumento, cd nos lleva a nuestro directorio home. Ejemplos:
cd ~/proyectos/porfirinas nos lleva al directorio porfirinas que es un subdirectorio de proyectos, que es un subdirectorio de nuestro directorio home.
cd ../calculos nos lleva al directorio calculos que es un subdirectorio del directorio padre de nuestro directorio actual.

	
#### mkdir *nombredirectorio*  

Crea un directorio con el nombre especificado. Uno puede entregar un camino (path) absoluto, partiendo desde la raíz (ej. mkdir /home/rmera/proyectos) o simplemente un nombre (ej. mkdir proyectos). En el último caso, mkdir crea un subdirectorio en el directorio actual.

#### rm [-R -f]    *archivo* 

Borra un archivo. Si se intenta borrar un directorio, no lo hace e imprime un error.  Si se usa la opción “-R” (borrado recursivo) se puede borrar un directorio. Todo lo que contenga el directorio, se borrara tambien. En ocasiones, rm pide confirmar que se desea borrar un archivo, la opción “-f” (forzar) hace que todos los archivos se borren sin pedir confirmación. 

#### cp [-R] *archivo1 archivo2*  

Hace una copia de archivo1 llamada archivo2. Si archivo1 es un directorio se debe usar la opción -R, que copiara todos los contenidos de ese directorio a archivo2.

#### mv *archivo1 archivo2*   

Mueve archivo1 a archivo2. Puede usarse para mover un archivo a un nuevo directorio (ej mv file ../file) o simplemente para renombrar un archivo.

#### ln [-s] *archivo1 archivo2*  

Crea un “link” del archivo1 con el nombre de archivo2. archivo2 podra usarse como si fuera archivo1, y modificar uno de ellos afectará al otro (sin embargo si archivo2 se borra, archivo1 no se borrara. Si arechivo1 se borra, archivo2 pasa a ser un “link roto”, que no lleva a ninguna parte). Los links son equivalentes a los “accesos directos” de windows. Por razones que van  más allá del propósito de este curso, el comando ln siempre debe usarse con la opción “-s”.

#### cat  *archivo1 archivo2* ...  

Imprime el contenido de el o los archivos que se entreguen como argumentos en la salida estándar. El nombre del comando viene de “concatenar” que e slo que hace si se le entregan varios nombres de archivos.

#### tail [-f] *archivo*  

Muestra las últimas líneas de un archivo. Si el archivo está siendo escrito y quiere verse como cambia en tiempo real puede usarse la opción f (follow). Si se usa esta opcion, se requerirá ctrl+C para salir del programa.

#### less  *archivo* 

Es una especie de visor de texto, que no permite editar. Si no se le entrega un argumento, mostrará lo que se le entregue en la entrada estandar.

#### pwd  

Imprime el nombre del directorio actual en la salida estándar.

#### wc *archivo* 

Imprime el número de palabras en un archivo (entre otros datos). Si no se le entregar un archivo, imprimirá el número de palabras de lo que se le entregue en la entrada estándar.

#### echo *texto*  

Imprime en la salida estándar lo que se le entregue como argumento.  La utilidad de este programa queda clara mas adelante.

#### touch *archivo*   

Crea un archivo vacío o actualiza la fecha de última modificación de un archivo, sin realmente modificarlo.

#### wget   *direcciondeinternet/archivo*

Baja el archivo dado de la direccion de internet (esto es, una direccion IP o el nombre de un servidor). Solo funciona si el servidor es de acceso publico (osea, no requiere autenticación).




## Comandos intermedios

#### su *usuario* 

Transforma al usuario actual en usuario. Si no se entrega ningun usuario, transformara al usuario en administrador de sistemas, o “root”. Obviamente, requiere que se entregue la contrasena del usuario a transformarse en.

#### du [-sh] *archivo*  

Imprime el uso de disco de los archivos que se le entreguen. La opcion “-h” debe utilizarse siempre, ya que hace que los resultados sean entendibles por humanos (osea,
GB, MB, kB, etc). Si el archivo es un directorio, du mostrara el uso de disco por cada archivo, salvo que se entregue la opcion -s (summary), en cuyo caso se entregara solo el total. 

#### df [-h]   

Muestra el espacio libre y usado en los medios de almacenamiento (discos) disponibles, la opcion -h tiene el mismo significado que en el comando du

#### free [-h]   
Muestra la memoria (i.e. RAM) total, usada y disponible, la opcion -h tiene la misma funcion que en los dos comandos anteriores.

#### chmod [-R] *permiso archivo*  

Cambia los permisos del archivo. Los permisos son lectura (r ), escritura (w) y ejecucion (x) y se dan y quitan con “+” y “-” respectivamente. Por ejemplo:

```
chmod +r file.txt
```

Autorizaria a otros a leer el archivo file.txt.  Chmod puede usarse para dar permisos solo a algunos usuarios, pero ese uso va mas alla de los propositos de esta guia. Si estamos cambiando los permisos de un directorio podemos usar la opcion -R para que el cambio afecte a todo el contenido de ese directorio

#### chown [-R] *usuario.usuario archivo* 

Cambia al propietario de un archivo al usuario de preferencia. La razon por la que el number de usuario se entrega dos veces separada por un punto es que en UNIX no hay solo usuarios, si no que estos pueden juntarse en grupos. chown requiere que se entregue un grupo del usuario (cada usuario puede pertenecer a varios grupos). 
Cada usuario pertenece por lo menos a un grupo con su nombre. La opcion -R cumple la misma funcion que en chmod.

#### sed  [-i]  ‘s/*patron1*/*patron2*/g’ *archivo*  

Busca patron1 en archivo y lo reemplaza por patron2. Los patrones pueden ser [expresiones regulares](https://github.com/rmera/docencia/wiki/expresiones_regulares).
Si se utiliza la opcion g al final (como aparece al principio de este parrafo) se reemplazan todas las ocurrencias de patron1, en caso contrario, se reemplaza solo la primera ocurrencia de cada linea. La opcion “-i” (“in place”) hace que sed modifique el mismo archivo de entrada. Si no se entrega, sed imprime la version modificada del archivo en la salida estandar.

#### grep [-i -v] “*patron*” *archivo*  

Busca en archivo todas las lineas donde ocurra el patron dado, y las escribe en la salida estandar. Si no se entrega un archivo, grep analizara lo que llegue por la entrada estandar, por lo que es facil acoplarlo con tuberias a la salida de otro programa.
“patron” es una [expresion regular](https://github.com/rmera/docencia/wiki/expresiones_regulares). La opción -v imprime las lineas que NO contengan el patron.

La opcion "-i" ignora las mayuculas. El ejemplo:

```
grep -i “FINAL”  mycalculation.out
```

imprimira las lineas de mycalculation.out que contengan las expresiones FINAL, final, Final, fiNAL, etc.


#### find  *path*  -name “*nombre*” [-print -delete -exec *comando* \{\} \; ]

Find es un programa mas complejo que los vistos anteriormente. Es mas, en su complejidad, ignora algunos de los puntos de la filosofia de UNIX. Pese a esto, puede llegar a ser bastante util. Aca ensenamos solo una parte, la que consideramos mas util, del uso del programa.

find busca en el *path* dado (osea, en un directorio, incluyendo todos sus subdirectorios) archivos con el nombre dado (en el nombre pueden usarse asteriscos “\*” para simbolizar cualquier caracter o combinacion de ellos, o “?” para simbolizar un caracter cualquiera), pero no expresiones regulares. Cada vez que encuentre un archivo con el nombre dado, ejecutara una o mas acciones. Algunas acciones comunes son -print (simplemente imprime en la salida estandar el nombre del archivo encontrado, incluyendo su ubicacion), -delete (borra el archivo encontrado) y -exec.

Ejemplos:

```
find   . -name “*.txt”  -print
```

Busca archivos que terminen en .txt  en el directorio actual y todos sus subdirectorios, imprimiendo el nombre de cada archivo encontrado.

```
find /  -name “*calculo*” -delete  
```

Busca y borra en todos los directorios (recordar que / contiene a todos los otros directorios) archivos que contengan el la expresion “calculo” en el nombre.

**-exec** es una accion compleja. Ejecuta un comando dado cada vez que se encuentra un archivo. Si se quiere entregar el nombre del archivo encontrado al comando, se escribe la expresion “\{\}” que sera reemplazada por el nombre del archivo encontrado. Al terminar el comando se escibre la expresion “\;” El por que son necesarias las barras invertidas (backslash, “\”) va mas alla de los objetivos de este material).

Ejemplos:

```
find  $HOME  -name “*.tmp”   -exec wc \{\} \;     
```

Ejecutara  

wc *archivo*

para cada archivo encontrado, por lo que este comando imprimira el numero de palabras de cada archivo que termine en .tmp en el directorio home.

Es posible combinar varias acciones:

```
find  /etc  -name “*.conf”   -print -exec grep “hostname”  \{\} \;    
```

Para cada archivo que termine en .conf del directorio /etc (o sus subdirectorios), find imprimira su nombre (accion print) y luego ejecutara grep. El resultado final del comando es que para cada archivo .conf se imprimira su nombre y todas las lineas que contengan la expresion “hostname”. 
 

#### tar   

Aunque en menor medida que find, tar es un comando complejo, que también va contra la filosofía UNIX. Aun asi, es practicamente indispensable. La función de tar es juntar varios archivos en uno solo, y, si se quiere, comprimirlos, de modo de formar el equivalente a un archivo .zip (de hecho, los archivos creados con tar pueden extraerse con WinZip).  Para comprimir archivos:


* tar   cvzf  *nombredearchivocomprimido*.tgz  *patron*

* tar  cvjf   nombredelarchivocomprimido.tbz *patron*

Las opciones deben darse en el orden indicado.

Estos dos comandos agregan todos los archivos del directorio actual que calcen con el patron dado a un archivo comprimido. En el primer caso el archivo se comprime con el programa gzip,
mientras que en segundo se usa el programa bzip2. El primer programa comprime mas rapido mientras que el segundo logra archivos mas pequenos.  Las extensiones son las que se usan convencionalmente para los archivos creados con tar y comprimidos con los respectivos programas. Las extensiones tar.gz y tar.bz2, respectivamente, tambien se utilizan.

Las opciones son entonces “c”: crear un nuevo archivo, “v”: Imprimir informacion adicional sobre el proceso (puede omitirse), “z” o “j”, indican la herramienta de compresion a utilizar, y f, que va seguido por el nombre del archivo.

Ejemplos:

```
tar cvzf   geometries.tgz  *.xyz       
```

Crea el archivo comprimido geometries.tgz que contiene todos los archivos del directorio actual que terminen en .xyz.

```
tar cvjf  calculation.tbz  *  
```

crea el archivo comprimido con bzip2 calculations.tbz  que contiene a todos los archivos del directorio actual.


Para descomprimir, simplemente se utiliza la opcion “x” en lugar de “c”. 

Ejemplo:

```
tar xvjf calculation.tbz   
```

Extrae el contenido del archivo calculation.tbz en el directorio actual.


#### nohup *comando*

Normalmente, como veremos mas adelante, al cerrar una sesion de shell (por ejemplo, al desconectarnos del computador), todos los programas que estemos ejecutando seran cancelados. Esto puede prevenirse con el comando nohup (*no-hang up*). Es recomendable utilizarlo con el modificador “&” para que el comando se ejecute en el background, y redirigir la salida del programa a un archivo utilizando “\>” . Ejemplo:

```
nohup  ridft  > ridft.out &
```

#### ssh   *usuario*@*computador*  

Inicia una sesion de shell remota en el computador objetivo con el usuario dado. “computador” puede ser una direccion IP o el nombre de un host. ssh pedira un password para el usuario, y si este es correcto, iniciara una sesion de shell en la que el usuario podra usar los comandos vistos en este curso. Toda la conexion es segura (cifrada o encriptada) de ahi el nombre, secure-shell.

#### sftp  *usuario*@*computador*

Inicia una sesion de transferencia de archivos con el computador dado. El comando funciona de manera similar a ssh, pero una vez iniciada la sesion los comandos de los que se dispone difieren:
	Algunos comandos disponibles en una conexion sftp:

*	ls:  Igual que el comando de UNIX en el computador remoto
*	lls: Igual, pero en el computador local
*	mkdir: Igual que el comando de UNIX, en el computador remoto
*	cd: En el computador remoto
*	lcd: En el computador local
*	get archivo   Baja el archivo dado desde el computador remoto al local
*   put archivo   Sube el archivo dado desde el computador local al remoto. 




