# El Teorema de Bayes.

En varios casos nos enfrentamos a problemas del tipo "Cual es la probabilidad de que X sea cierto si sabemos que Y es cierto?"

La probabilidad de la pregunta se conoce como "Probabilidad Condicional", y se denota P(X|Y).

Tomemos los casos de COVID19 en Chile como ejemplo. Sabemos que es muy dificil realizar tests a todas las personas infectadas, por lo que el numero de casos confirmados es, casi seguro, menor que el numero de contagiados reales.
Sin embargo, si conocemos el numero de personas hospitalizadas por la enfermedad (pacientes serios o criticos). Podemos usar ese numero para estimar el numero de enfermos totales.

En este caso, queremos conocer la probabilidad de tener **E** personas enfermas si sabemos que las personas hospitalizadas son un numero conocido **H**. Queremos determinar **P(E|H)**

Que es lo que sabemos?  Sabemos algo importante, el porcentaje de personas enfermas que requieren hospitalizacion Al menos, podemos obtener un estimado razonable de este numero mirando el caso de un pais que tenga muy alta cobertura de tests, digamos, Alemania. Tomando los numeros que aparecen en [aqui](https://www.worldometers.info/coronavirus/) podemos concluir de Alemania que el porcentaje de hospitalizacion es cercano al 3.6% de los casos totales. Es decir conocemos la probabilidad de tener **H** hospitalizados si tenemos **E** personas enfermas totales. Conocemos **P(H|E)**.

Como podemos determinar **P(E|H)** si conocemos **P(H|E)**. Ahi es donde entra el teorema de Bayes! Veamos la formula. Para nuestro problema, el teorema seria:

![f1](https://chart.apis.google.com/chart?cht=tx&chl=P(E|H)=\frac{P(H|E)P(E)}{P(H)})

Notese que aparecen dos funciones que no habiamos visto!

1. **P(E)** es la probabilidad *a priori* de que E personas esten enfermas. Como no tenemos ningun dato, vamos a dejarla como "uniforme". Es decir, la misma probabilidad para todo E.

2. **P(H)** es la probabilidad de que tengamos H pacientes hospitalizados, independiente del numero de enfermos. En otras palabras, es **P(H|E)** integrada en E desde 0 hasta infinito:

![f2](https://chart.apis.google.com/chart?cht=tx&chl=P(H)=\int_0^{\infty}P(H|E)P(E)dE)


Entonces, los valores que necesitamos son la integral de **P(H|E)** de 0 a infinito, para el denominador, y el valor de P(H|E) para un H dado. Aca tenemos un problema. Sabemos que la probabilidad de que una persona enferma requiera hospitalizacion es 0.36%, pero cual es la probabilidad de que H personas requieran hospitalizacion si hay E enfermas? Esto es similar a la probabilidad de sacar X "caras" al lanzar una moneda Y veces, si la probabilidad de sacar cara en cada lanzamiento es de P%. Conociendo P, la respuesta la da la llamada *distribucion binomial*.  Entonces, en nuestro caso, P(H|E) es la distribucion binomial con P=0.36%.
Por si acaso tuvieramos una pequena incerteza en el numero de hospitalizados (puesto que cambia con rapidez) en vez de tomar el valor de P(H|E) para un unto H, voy a tomar la integral de la funcion entre dos puntos H<sub>1</sub> y H<sub>2</sub>.

Ya casi tenemos el resultado!

Ahora mismo tenemos todo para obtener la probabilidad de tener E personas enfermas dado que hay H hospitalizadas.
El problema es que esa es la probabilidad de tener *exactamente* E personas enfermas, que nunca va a ser un numero muy grande. Lo que realmente queremos es la probabilidad de tener E personas enfermas *o menos*. Es decir, la sumatoria de todo lo que hicimos, entre 0 y E. Lo que tenemos que calcular seria:

![f3](https://chart.apis.google.com/chart?cht=tx&chl=\sum_0^E\frac{\int_{H_1}^{H_2}P(H|E)P(E)dH}{\int_0^{\infty}P(H|E)P(E)dE})

Puesto que **P(E)** es uniforme (basicamente, 1) podemos sacarla y obtener:

![f3](https://chart.apis.google.com/chart?cht=tx&chl=\sum_0^E\frac{\int_{H_1}^{H_2}P(H|E)dH}{\int_0^{\infty}P(H|E)dE})

No se preocupen, no tienen que hacer el calculo ustedes mismos. Aca puse un programita que, dados los numeros, hace las matematicas por Uds:

[http://raul.0x0f.space:8080](http://raul.0x0f.space:8080)

Felices calculos!

## Recursos
1. https://www.youtube.com/watch?v=HZGCoVF3YvM
2. https://www.youtube.com/watch?v=R13BD8qKeTg
3. https://www.youtube.com/watch?v=9TDjifpGj-k

## 
 **Pd.** El estimado basado en este metodo es mas o menos crudo. Para el porcentaje de hospitalizacion, simplemente tome la cantidad de hospitalizados actuales y la cantidad de casos activos actuales en Alemania. Como todo el material de esta wiki, el objetivo es ensenar, no entregar predicciones.