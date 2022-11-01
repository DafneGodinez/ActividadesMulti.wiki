# Actividad 1.3

## Introducción

Un thread, subproceso o también conocido como hilo, es una entidad de código, normalmente pequeña, son más fáciles de gestionar dentro de un proceso, y se ejecuta en un contexto en específico.

El término concurrencia puede llegar a ser confundido con el paralelismo, sin embargo no son lo mismo, en términos simples, la concurrencia es realizar múltiples tareas en un lapso de tiempo, pero no precisamente en paralelo, y no de manera secuencial. Por otra parte, el paralelismo se refiere a poder hacer distintas tareas de manera simultánea, es decir al mismo tiempo.

Si bien el uso de threads es una herramienta bastante útil para optimizar y agilizar los procesos de un programa, es muy importante conocer su funcionamiento y así evitar problemas de concurrencia y memoria compartida, es por eso que también existen maneras de desarrollar threads y sincronizarlos al realizar sus respectivas tareas

## Desarrollo 

Ejecutar el código de muestra ("Procesadores multiples en accion") con 3, 6, 9, 12, 15 y 18 threads. Para cada caso, ejecute el programa al menos 15 veces. 

Para esta actividad el objetivo fue comparar qué tan aleatorios eran los resultados de qué número de thread usaba primero, iniciando en 3 y hasta los 18 threads.

Para cada caso se ejecutó el código 15 veces y se observó cuál thread era el que atendía primero la solicitud. Después de esto los resultados se fueron colocando a manera de gráfica para poder observar el comportamiento en cada uno de los casos.

## Resultados 

### Con 3 hilos:

![Captura desde 2022-10-31 10-57-40](https://user-images.githubusercontent.com/100607631/199308215-91986a0f-b617-462b-b984-a24771741613.png)

### Con 6 hilos:

![Captura desde 2022-10-31 10-58-17](https://user-images.githubusercontent.com/100607631/199308249-0ee0bdca-952d-457d-b63c-dbdff4cd44e7.png)

### Con 9 hilos:

![Captura desde 2022-10-31 10-58-34](https://user-images.githubusercontent.com/100607631/199308293-75e44373-5c90-4af5-997a-1ffb8db4ba80.png)

### Con 12 hilos:

![Captura desde 2022-10-31 10-58-56](https://user-images.githubusercontent.com/100607631/199308367-108a5c53-f8f8-4bd5-8350-3b4d1b556759.png)

### Con 15 hilos: 

![Captura desde 2022-10-31 10-59-17](https://user-images.githubusercontent.com/100607631/199308409-563f4fe8-9845-4bb7-8616-7fe231e49fd4.png)

### Con 18 hilos: 

![Captura desde 2022-10-31 10-59-42](https://user-images.githubusercontent.com/100607631/199308463-40d19a0e-1a1b-47c8-b820-21586a8b075b.png)

## Código:

Librerías a usar
```C
#include <stdio.h> 
#include "omp.h"
```
Definimos el número de threads
```C 
#define NUM_THREADS 3 
```
Paralelizamos el proceso con pragma parallel 
```C 

#pragma omp parallel 
{
    
    int ID = omp_get_thread_num();
    printf("Procesadores(%d)", ID);
    printf("Multiples(%d)", ID);
    printf("en acción(%d) --- \n", ID);

}
```

## Conclusiones

Por los resultados obtenidos en las gráficas para cada una de las distintas pruebas, si bien, no se observa una fluctuación drástica en quién era el thread que atendía primero, se puede observar que siempre existía un cambio, esto sucede debido a qué thread es el que está disponible primero para atender la solicitud. En las 15 veces que se repetían las corridas del código, no pasó por todos los threads como el primero en atender, normalmente oscilaba entre los threads 1 y 2. 


