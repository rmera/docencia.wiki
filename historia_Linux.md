# Algunas definiciones

**Nota**: No todas estas definiciones son “canónicas”, si no que están en el contexto de esta guia.

1. **Licencia**:  Cuando uno compra/obtiene un programa, al menos según la ley norteamericana, uno no lo compra realmente, si no que compra el derecho a usarlo y/o distribuirlo bajo ciertas condiciones. La licencia estipula esas condiciones. 

1. **Open source (codigo abierto)/Free software (software libre)**:  Básicamente implican que el programa, documento u otra propiedad intelectual puede redistribuirse libremente, incluyendo la redistribucion de modificaciones o trabajos derivados (osea, un programa puede ser gratis, pero no open source, como el plugin de Flash para un navegador, u open source pero no gratis, aunque el mercado hace esto difícil).  Otras exigencias pueden existir como crédito al autor original, o exigir que cualquier trabajo derivado sea también open-source.

Algunas licencias libres u open-source populares son la BSD, la GPL del proyecto GNU, y las licencias “Attribution” y  “Share-alike” the Creative Commons.

1. **UNIX**: Familia de sistemas operativos similares, uno de cuyos miembros es Linux (tecnicamente, cualquier sistema operativo que implemente un estandar conocido como POSIX).

# Historia y arquitectura básica de UNIX

UNIX es una familia de sistemas operativos similares y (hasta cierto punto) compatibles entre si. El UNIX original fue creado en los 70 por Ken Thompson (ken) y Dennis Ritchie (dmr) en los laboratorios Bell (actualmente, AT&T).  Hoy en dia existen varios sistemas operativos de la “familia UNIX” que agrupa a FreeBSD, OpenBSD, Linux, Darwin (MacOS X), etc. Varios de estos son “libres” (software libre). 

## Composición de un sistema UNIX (Kernel - Programas - Shell)
Un sistema operativo UNIX consiste en varias partes que operan en forma orquestada, conforme a la filosofia UNIX descrita más adelante. Estas partes son.

1. Kernel o núcleo: El sistema operativo propiamente tal, el programa que comunica a la máquina con todos los otros programas. El kernel gestiona los recursos como memoria, tiempo de procesador,  se asegura de que ningún programa  “invada” el espacio de otro, termina (“mata”) programas cuando es necesario, etc.

1. Programas/librerías: Los programas que realizan las tareas que el usuario requiere, desde
procesadores de texto, reproductores de video, visores moleculares, y las librerias que realizan
tareas requeridas por estos programas, etc.

1. Interfaz de usuario o shell: Un programa o conjunto de ellos destinado a interaccionar con el usuario, transmitiendo su voluntad a los otros programas. Ejemplos de interfaces son entornos graficos (tipo windows) con los que uno interacciona principalmente con el mouse, y la interfaz de linea de comandos (“terminal”), en la que uno ingresa comandos que son transmitidos a programas. Normalmente, el nombre “shell” se usa solo para el segundo tipo de interfaz.

En el caso de Linux, el nombre corresponde al kernel, mientras que de las otras herramientas, una gran parte provenientes del proyecto GNU. Este sistema hibrido se denomina a veces GNU/Linux, pero llamarlo simplemente Linux es mas comun.

## Distribuciones de Linux

Como lo que llamamos Linux es en realidad una mezcla del programa Linux con una variedad de herramientas,  que suelen ser open source. muchas empresas y grupos de personas distribuyen versiones (distribuciones) de Linux con distintos instaladores del sistema, pequenas diferencias en las herramientas incluidas, y distintas formas de instalar programas.  Algunas distribuciones populares son Ubuntu, Fedora, Debian, Red Hat y OpenSuse, Gentoo y Slackware. Algunas distribuciones incluyen software no-open source mientras otras son más estrictas. Las distribuciones mas usadas de Linux (hasta donde sé) son Ubuntu y Fedora. Ambas son recomendables para principiantes. La distribucion Linux Mint también es aconsejable.

La gente con deseos de aprender sobre el funcionamiento interno del sistema (y con la energia y tiempo para ello) puede probar Slackware, Gentoo o Arch. Las tres estan bien documentadas. Generalmente, uno no deberia empezar usando Linux con estas distribuciones, sino que deberia antes tener alguna experiencia con distribuciones de facil uso, como las mencionadas en el parrafo anterior.


## La filosofia UNIX

1. Transparencia   En UNIX toda la configuracion del sistema se hace mediante archivos de
texto.  Un usuario capaz no necesita nada mas que un editor de texto para modificar el comportamiento de cualquier parte del sistema. Asi mismo, los programas se comunican entre si mediante texto normal, legible por humanos.

1. Ortogonalidad: La filosofia UNIX consiste en dividir para triunfar. Un sistema Unix deberia funcionar con varios programas distintos, cada uno de los cuales cumple una funcion especifica, que se comunican entre sí mediante texto simple (como dijimos, legible por humanos). Estos programas operan en forma independiente.

1. Simplicidad/minimalismo:  UNIX esta pensado para ser simple. Por esa razon, todo en UNIX se
representa de la misma manera: Como un archivo. Archivos de texto y programas, por supuesto, pero tambien dispositivos (impresoras, webcams, discos duros) y hasta la informacion proporcionada por el kernel, el hecho de que UNIX puede configurarse directamente con archivos de texto, sin necesitar programas especiales, es parte tambien del minimalismo de UNIX. Notese que “simple” no significa “facil” (para el principiante al menos) y de hecho a veces ambos son excluyentes.

Estos preceptos son mas un ideal que algo que se cumpla en forma absoluta, sobre todo en la actualidad. Las distribuciones populares de Linux proporcionan varias herramientas (programas) para configurar el sistema, lo que puede hacer dificil configurarlo “a mano” (de hecho, imposible en distribuciones salvo Slackware, Gentoo y otras excepciones). Incluso en el UNIX “original” existen herramientas que violan algunos de estos preceptos.











##
Copyright (c) Raul Mera A.

**Todo el contenido de esta wiki está bajo una [Licencia Creative Commons Atribución-CompartirIgual 4.0 Internacional](https://creativecommons.org/licenses/by-sa/4.0/)**

