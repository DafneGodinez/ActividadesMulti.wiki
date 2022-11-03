# Actividad 1.4

## Introducción 

La programación multihilo es la que se basa en paralelismo de tal manera que se realizan distintas tareas en el mismo proceso.
Son distintos hilos los que actúan como mini procesos, que se crean para que realicen mismas operaciones o diferentes tareas. Es una clase de paralelismo que nos permite dividir el trabajo y optimizar procesos.

Una ventaja principal del multihilo es que permite escribir programas que sean eficientes ya que esto permite que se utilice el tiempo de inactividad que normalmente ocurre en los  programas.


## Desarrollo 

Usando el programa del área bajo la curva, determine el número de threads óptimo para el cálculo de la solución con el mayor número de puntos que permita la arquitectura de su procesador. 

Mostrar una gráfica que permita observar como determinó su resultado y la selección de número de threads en cada prueba. 

Como primer paso para esta actividad, usamos el código para determinar la curva, pero sin usar hilos. Este código lo utilizamos para determinar el número máximo de pasos que podríamos usar. En este caso, el número máximo fue de 1*10⁹, este número ahora se utilizará para el segundo programa, que calcula el área bajo la curva, pero ahora paralelizado, se le indica cuántos threads usar. Este programa se corrió de 10 en 10 threads así hasta llegar a 100 threads, de igual manera se midió el tiempo que le tomaba en cada corrida ejecutar el programa con más número de threads

## Resultados

Después de hacer la tabla correspondiente con el número de threads y el tiempo que tardaron, se generó una gráfica para observar el comportamiento del tiempo, quedando de la siguiente manera:

![imagen](https://user-images.githubusercontent.com/100607631/199806729-480d6b11-2f8e-4f4f-9da2-49fb39f710bd.png)

## Conclusiones

Se puede observar que efectivamente, al principio, cuando se usan menos threads, el tiempo aumenta, y aunque hay un momento en donde el tiempo ya varía en lo mínimo, también hay oscilaciones que indican que con más threads tardan un poco más. Esto se puede deber a los diferentes procesos que la computadora esté realizando en el momento en que se corre el programa. Pero denotan que la corrida tarda milisegundos de más, aunque haya más threads. 
Podemos ver que alrededor de los 100 threads en adelante los tiempos comienzan a ser similares, las variaciones son mínimas, aunque sí hay pequeños picos.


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
