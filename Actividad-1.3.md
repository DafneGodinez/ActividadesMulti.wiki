## Actividad 1.3

Ejecutar el código de muestra ("Procesadores multiples en accion") con 3, 6, 9, 12, 15 y 18 threads. Para cada caso, ejecute el programa al menos 15 veces. Realice una gráfica mostrando la forma en cada uno de los threads solicitados atiende el llamado de servicio. Trabajo individual en formato de reporte

### Con 3 hilos:

### Con 6 hilos:

### Con 9 hilos: 

### Con 12 hilos:

### Con 15 hilos: 

### Con 18 hilos: 

### Gráfica resultante:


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


