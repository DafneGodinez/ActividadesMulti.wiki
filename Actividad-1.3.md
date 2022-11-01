## Actividad 1.3

Ejecutar el código de muestra ("Procesadores multiples en accion") con 3, 6, 9, 12, 15 y 18 threads. Para cada caso, ejecute el programa al menos 15 veces. Realice una gráfica mostrando la forma en cada uno de los threads solicitados atiende el llamado de servicio. Trabajo individual en formato de reporte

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


