Welcome to the ProyectoFinal-TopicosEspecialesI wiki!

# Proyecto final de tópicos especiales I

Este proyecto fue desarrollado utilizando las librerías **Numpy , Scipy y Tkinter** del lenguaje de programación Python.

El proyecto radica en la simulación de un sistema dinámico que ilustra un modelo competitivo de dos especies, 
quiere decir que 2 especies compiten entre sí para obtener un recurso (alimenticio) en común.

La competición implica que el incremento del número de miembros de una especie
tiene un efecto contrario al crecimiento de los miembros de la otra, y esta sobre la otra, dado el caso contrario.

Contemplamos como variables las siguientes:
* a = tasa de crecimiento de especie 1
* b = tasa de crecimiento de especie 2
* 𝐾 el tamaño de población sostenible para cada especie (k1 y k2)

Así mismo, consideramos el impacto competitivo de una especie sobra la otra:

* E12 = impacto competitivo por individuo que ejerce la especie 2 sobre la especie 1
* E21 = impacto competitivo por individuo que ejerce la especie 1 sobre la especie 2

Estas variables se disponen de esta manera:

𝑑𝑁1/𝑑𝑡 = 𝑟1𝑁1((𝐾1 − 𝑁1 − 𝛼12𝑁2)/𝐾1)  _ecuación para especie 1_

𝑑𝑁2/𝑑𝑡 = 𝑟2𝑁2((𝐾2 − 𝑁2 − 𝛼21𝑁1)/𝐾2)  _ecuación para especie 2_

Por lógica, sabemos que esta situación puede tener 4 posibles resultados:
* En dos situaciones una especie gana sobre la otra, donde la restante continúa su crecimiento.
* En la tercera situación cada especie se inhibe mutuamente hasta
la desaparición de la que menos densidad tuviera. Ambas especies resisten en un
equilibrio inestable, hasta que finalmente una especie gana.
* En la cuarta situación ninguna población puede llegar a un nivel capaz de
eliminar a la otra. Cada especie frena su propio crecimiento de población más
que el crecimiento de la otra especie.

Luego de la ejecución del código obtenemos los resultados de estado-fase y el comportamiento de las poblaciones de ambas especies según varíen los datos de entrada, en este caso controlado por el usuario.