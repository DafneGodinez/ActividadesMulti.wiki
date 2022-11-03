# Actividad 1.4

## Introcucción 

## Desarrollo 

Usando el programa del área bajo la curva, determine el número de threads óptimo para el cálculo de la solución con el mayor número de puntos que permita la arquitectura de su procesador. 

Debe mostrar una gráfica que permita observar como determinó su resultado y la selección de número de threads en cada prueba. 


## Código

```C
#include <stdio.h>
#include <omp.h>
static long num_pasos= 1000000000;
double paso;
#define NUM_THREADS 230
```
```C
void main(){
   int i, nthreads;
   double pi, sum [NUM_THREADS], t1, t2, tiempo;
   paso = 1.0/num_pasos,
   omp_set_num_threads(NUM_THREADS);
   const double startTime = omp_get_wtime();
   t1 = omp_get_wtime();
```
```C
    for (i=0, pi=0.0;i<nthreads;i++){
       pi+=sum[i]*paso;
   }

```
Paralelizamos el proceso para calcular la suma

```C
 #pragma omp parallel
   {
       int i, id, nthrds;
       double x;
       id = omp_get_thread_num();
       nthrds = omp_get_num_threads();
       if (id==0) nthreads = nthrds;
 
       for (i=id, sum[id]=0.0; i<num_pasos; i=i+nthrds){
           x=(i+0.5)*paso;
           sum[id]+=4.0/(1.0+x*x);
       }
   }
```

Calculamos el tiempo que se tardó la ejecución con threads

```C
       t2 = omp_get_wtime();
       tiempo =t2-t1;
       printf("pi = (%lf)\n", pi);
       printf("tomo (%lf) segundos \n", tiempo);
```
