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

### Probabilidad condicional
La probabilidad de la que hablamos en el parrafo anterior, es decir, la probabilidad de sacar un dulce rojo **si sabemos** que estamos sacando de la bolsa 3, se llama *probabilidad condicional*. Es la probabilidad de que algo ocurra *con la condicion* de que otra cosa ya haya ocurrido (en este caso, con la condicion de que hayamos seleccionado la bolsa 3).  En lenguaje estadistico, la probabilidad de que *algo* ocurra si es que una condicion se cumple se escribe

* P(algo|condicion)

Por ejemplo, la probabilidad de sacar un dulce rojo si sabemos que sacamos de la bolsa 3 se podria escribir **P(rojo|bolsa3)**. Esa forma de escribir la probabilidad condicional es importante, por que nos permite ahorrar mucho espacio, y la vamos a usar mas abajo. Detente un poco en esta seccion para asegurarte de que la recuerdas!

### El teorema de Bayes

Como vimos, la probabilidad condicional es muy facil de calcular en el caso anterior. Pero que pasa si queremos calcular la probabilidad opuesta? Es decir, sacamos un dulce de una bolsa cualquiera, y el dulce resulta ser azul. Sabiendo esto, cual es la probabilidad de que hayamos sacado de la bolsa 3? Es decir, cual es la probabilidad de haber elegido la bolsa 3 *con la condicion* de que el dulce que obtuvimos sea azul? O en lenguaje estadistico: **P(bolsa3|azul)**.  Aca la cosa se complica un poco. 

* Intuitivamente podemos decir que es imposible que la bolsa haya sido la 1, es decir, la probabilidad es cero para esa bolsa, **P(bolsa1|azul)=0** 

* Tambien podemos decirque es mas probable que la bolsa de donde salio el dulce azul sea las 2 que la 3 (porque hay mas dulces azules en la bolsa 2). **P(bolsa2|azul) > P(bolsa3|azul)**.

Calcular el numero exacto de la probabilidad parece mas dificil! Bueno, aca es donde entra el teorema de Bayes. 
El teorema de Bayes nos permite calcular una probabilidad condicional, si es que conocamos la probabilidad condicional *opuesta* Es decir, nos permite saber la **P(bolsa2|azul)** si conocemos **P(azul|bolsa2)** Esta ultima es muy facil de obtener, como ya vimos. Entonces, veamos la formula del teorema de Bayes. Sin asustarse! vamos a explicar cada parte:

* 


