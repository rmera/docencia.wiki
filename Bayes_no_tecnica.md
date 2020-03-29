En esta pagina *trato* de explicar el teorema de Bayes de forma no tecnica, con la menor cantidad de matematicas posibles.

Imaginemos que tenemos 3 bolsitas distintas de *M&M*:

1. Con 10 dulces rojos, y 10 verdes (total: 20).
2. Con 5 duces azules y 10 verdes (total: 15)
3. Con 5 dulces rojos, 3 azules, y 1 verde (total: 9)


El total de de dulces va a ser:    15 rojos, 8 azules, 21 verdes (total: 44).

Eso significa, que si sacamos un dulce de una bolsita, pero **no** sabemos 
de cual estamos sacando, la probabilidad de sacar un dulce rojo es de 15 entre 44 (15/44 = 0.34 = 34%)
La probabilidad de sacar un dulce azul es de 8 entre 44 (8/44 = 0.18 = 18%) y la probabilidad de sacar un dulce
verde es de 21 entre 44 (21/44 = 0.48 = 48%). En lenguaje estadistico, esas tres probabilidades se escriben de esta forma:

* P(rojo) = 0.34 = 34%
* P(azul) = 0.18 = 18%
* P(verde) = 0.48 = 48%

Si sabemos de que bolsita estamos sacando el dulce, la probabilidad de sacar uno de un color dado, cambia! por ejemplo, si sabemos que estamos sacando de la bolsita 3, la probabilidad de sacar un dulce rojo es de 5 entre 9 (5/9 = 0.56 = 56%), bastante mas alta que el 34% si no sabemos de que bolsita se trata.

## Probabilidad condicional
La probabilidad de la que hablamos en el parrafo anterior, es decir, la probabilidad de sacar un dulce rojo **si sabemos** que estamos sacando de la bolsa 3, se llama *probabilidad condicional*. Es la probabilidad de que algo ocurra *con la condicion* de que otra cosa ya haya ocurrido (en este caso, con la condicion de que hayamos seleccionado la bolsa 3).  En lenguaje estadistico, la probabilidad de que *algo* ocurra si es que una condicion se cumple se escribe

* P(algo|condicion)

Por ejemplo, la probabilidad de sacar un dulce rojo si sabemos que sacamos de la bolsa 3 se podria escribir **P(rojo|bolsa3)**. Esa forma de escribir la probabilidad condicional es importante, por que nos permite ahorrar mucho espacio, y la vamos a usar mas abajo. Detente un poco en esta seccion para asegurarte de que la recuerdas!

## El teorema de Bayes

Como vimos, la probabilidad condicional es muy facil de calcular en el caso anterior. Pero que pasa si queremos calcular la probabilidad opuesta? Es decir, sacamos un dulce de una bolsa cualquiera, y el dulce resulta ser azul. Sabiendo esto, cual es la probabilidad de que hayamos sacado de la bolsa 3? Es decir, cual es la probabilidad de haber elegido la bolsa 3 *con la condicion* de que el dulce que obtuvimos sea azul? O en lenguaje estadistico: **P(bolsa3|azul)**.  Aca la cosa se complica un poco. 

* Intuitivamente podemos decir que es imposible que la bolsa haya sido la 1, es decir, la probabilidad es cero para esa bolsa, **P(bolsa1|azul)=0** 

* Tambien podemos decirque es mas probable que la bolsa de donde salio el dulce azul sea las 2 que la 3 (porque hay mas dulces azules en la bolsa 2). **P(bolsa2|azul) > P(bolsa3|azul)**.

Calcular el numero exacto de la probabilidad parece mas dificil! Bueno, aca es donde entra el teorema de Bayes. 
El teorema de Bayes nos permite calcular una probabilidad condicional, si es que conocamos la probabilidad condicional *opuesta* Es decir, nos permite saber la **P(bolsa2|azul)** si conocemos **P(azul|bolsa2)** Esta ultima es muy facil de obtener, como ya vimos. Entonces, veamos la formula del teorema de Bayes, especificamente para nuestro problema. Sin asustarse! vamos a explicar cada parte:

![f1](https://chart.apis.google.com/chart?cht=tx&chl=P(bolsa2|azul)=\frac{P(azul|bolsa2)P(bolsa2)}{P(azul)})

* Ya sabemos lo que significa buena parte de la formula.   **P(bolsa2|azul)** es lo que queremos calcular y **P(azul|bolsa2)** es un dato conocido (0.33 o 33%. Entiendes por que?).  

* **P(bolsa2)** es lo que se llama probabilidad *a priori*. Es la probabilidad de sacar elegir la bolsa 2 *en general*, antes de tener ningun dato sobre el color del dulce que sacamos. En este caso, el valor para esta probabilidad es simplemente 1 entre 3 (1/3 = 0.33 = 33%), porque si no sabemos nada mas, no hay ninguna razon para pensar que una bolsa es mas probable que la otra.

* P(azul) Es simplemente la probabilidad de sacar un dulce azul, independiente de la bolsa (o, que es lo mismo, sin saber de que bolsa viene). Eso lo calculamos al principio de este articulo, cierto? es 8 entre 44 (8/44 = 0.18 = 18%).  

Entonces, tenemos todo! Reemplacemos los valores en la formula, y hagamos el calculo.

![f1](https://chart.apis.google.com/chart?cht=tx&chl=P(bolsa2|azul)=\frac{0.33*0.33}{0.18}=0.6=60%)

Si sacamos un dulce azul, la probabilidad de que viniera de la bolsa 2 es de 0.6, o de un 60%. Esto calza con nuestra intuicion de **P(bolsa2|azul) = P(bolsa3|azul)**.

## Discusion

El teorema de Bayes es muy practico, no es un "problema de libro de matematicas". Nos permite estimar, hacernos una idea racional sobre el mundo y, por tanto, tomar decisiones racionales. La forma en que normalmente se comprende el teorema de Bayes es que, tenemos una idea preeliminar (o *a priori*) de cual es la probabilidad de que algo suceda, y luego de obtener datos que no teniamos, usamos estos datos para "actualizar" nuestra idea. En el caso del ejemplo, nuestra idea *a priori* o preeliminar era que es igualmente probable elegir cualquiera de las 3 bolsitas (porlo que la probabilidad de haber elegido la bolsa dos era de 1 entre 3, 1/3 = 0.33 = 33%). Pero una vez que sacamos el dulce, y vemos que es azul, utilizamos este dato para actualizar nuestra idea, llegando a la conclusion de que la probabilidad de haber elegido la bolsa azul es de  0.6, o 60%.

### Algunas aplicaciones posibles:

####
 Una aplicacion muy interesante es saber si algo que nos dicen los medios o las autoridades (que corresponderia a nuestra idea previa, o *a priori*, en nuestro ejemplo anterior, a **P(bolsa2)**) es cierto o falso, considerando los datos que hemos obtenido, y que sabemos que son ciertos (en nuestro ejemplo, sabemos que sacamos un dulce azul).  

Por ejemplo, todavia al inicio de la epidemia de COVID19 (el 9 de febrero), se informaba que era una enfermedad muy letal, y que un 3-4% de los enfermos fallecian. Ese es un numero altisimo, considrando que la gripe porcina de 2009 tuvo una fatalidad menor al 0.1%.  Sin embargo, fuera de China continental, el numero de casos totales era de 370 en ese momento, y una persona fallecida (segun [esta pagina](https://www.worldometers.info/coronavirus/) ). Cual es la probabilidad de que haya algo "raro" con la informacion de China continental? En ese caso, queremos calcular la probabilidad de que la mortalidad sea efectivamente de 4%, dado que en fuera de China hay 370 casos y un fallecido. Nuestra creencia *a priori* podemos dejarla en 50% (ni confiamos ni desconfiamos de la informacion oficial). La probabilidad de encontrar 1 fallecido en 370 casos se saca de una funcion matematica, que no vamos a discutir aqui (para un ejemplo similar,tratado con detalle, vean [esta pagina de la wiki](https://github.com/rmera/docencia/wiki/Bayes) ), pero que es la misma funcion que se usa para calcular la probabilidad de sacar 5 caras al tirar una moneda 30 veces, si la moneda no tiene truco (es decir, si hay un 50% de probabilidad de sacar cara, cada vez).


La respuesta es que era muy probable que hubiera algo raro. Que pasaba? No era el caso que el gobierno chino ocultara informacion. Ahora sabemos que lo que parece haber ocurrido  es que la fatalidad es de 3-4% **si y solo si el sistema de salud colapsa**.  China, al principio, fue tomada por sorpresa y sus sistema de salud colapso, mientras que, fuera de China, habia pocos casos, por lo que el sistema de saludo podia brindar atencion a todo el mundo. Rapidamente, sin embargo, China fue capaz de recuperarse.

Se les ocurre alguna otra aplicacion del teorema de Bayes? Piensenla un poco, seguro que van a encontrar!


## 
Pd. Como siempre, la falta de tildes se debe a mi teclado en ingles :-)
