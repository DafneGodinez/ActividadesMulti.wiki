# Actividad 1.5

## Introducción 

La programación multihilo es la que se basa en paralelismo de tal manera que se realizan distintas tareas en el mismo proceso.
Son distintos hilos los que actúan como mini procesos, que se crean para que realicen mismas operaciones o diferentes tareas. Es una clase de paralelismo que nos permite dividir el trabajo y optimizar procesos.

Una ventaja principal del multihilo es que permite escribir programas que sean eficientes ya que esto permite que se utilice el tiempo de inactividad que normalmente ocurre en los  programas.

Utilizar hilos en nuestros programas no siempre significa que mientras más hilos, mayor rendimiento, se debe buscar el número óptimo de acuerdo a las especificaciones del dispositivo y de acuerdo al problema a resolver. Usar hilos mejora el rendimiento de nuestra computadora, pero siempre se deben tomar en cuenta otros factores que influyen, no sólo el número de hilos a usar 


## Desarrollo 

Desarrollar los programas necesarios para medir:

1. Velocidad de lecto-escritura de la memoria RAM de su equipo mediante threads en comparación con la cache 

2. Velocidad de lecto-escritura del disco duro de su equipo mediante threads en comparación con la cache

3. La operación matemática(exponencial, potencia, trigonométrica, etc.) más lenta en comparación con la suma.

Para el primer inciso se ocupó el archivo de euler array, ya paralelizado, con 6 threads, y un número de pasos de 2500000, este archivo se comparó con el programa del área bajo la curva, de igual manera, ya paralelizado. Hacemos la corrida de ambos programas, bajo las mismas condiciones y determinamos cuál fue el de mejor speedup.

Para el segundo caso se ocuparon el programa de euler.c que representa el disco duro, y el de el área bajo la curva, representando la caché, hacemos el mismo procedimiento como en el caso anterior, y determinamos, por los tiempos, cuál es más rápido. 

En el último caso, simplemente al archivo de euler.c, le cambiamos la operación con la que trabaja, por operaciones matemáticas, como lo es la exponencial, seno, coseno, tangente, cotangente y raíz cuadrada, sacamos sus respectivos tiempos y determinamos el más lento.


## Resultados

### 1) RAM vs Caché
Euler array paralelizado vs suma.c 
### 2) Disco duro vs Caché
Disco duro:
### 3) La operación matemática más lenta 
- Euler 
- Exponencial 
- Seno 
- Coseno
- Tangente 
- Raiz Cuadrada
- Potencia



## Código 

### euler_array.c


### suma.c
### 

## Conclusiones



