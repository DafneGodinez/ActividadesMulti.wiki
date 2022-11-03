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

RAM -> euler array

Disco Duro -> euler 

Caché -> suma con threads

### 1) RAM vs Caché
Euler array paralelizado vs suma.c 
- RAM 

![imagen](https://user-images.githubusercontent.com/100607631/199828511-a38a9c2d-cce5-4e27-917a-71e3305a46b0.png)

- Caché

![imagen](https://user-images.githubusercontent.com/100607631/199825293-1087e9a0-dae0-4aaf-a8f9-a4bf77732e4b.png)

Es más rápido en la RAM

### 2) Disco duro vs Caché
- Disco duro:

![imagen](https://user-images.githubusercontent.com/100607631/199831790-bed3e519-473d-4659-a5ff-3fd5be190003.png)

- Caché:

![imagen](https://user-images.githubusercontent.com/100607631/199831854-168ab63d-df9b-4678-bb22-e51b077b7368.png)

Es más rápido en la caché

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
```C
#include <stdio.h>
static long num_pasos = 100000000;
double paso;
int main(){
	int i;
	double x, pi, sum=0;
	paso = 1.0/num_pasos;

	for (i=0; i<num_pasos;i++){
		x=(i+0.5)*paso;
		sum=sum+4.0/(1.0+x*x);
	}
	pi = paso*sum;
	printf("pi =(%lf)\n", pi);
}

```
### Suma paralelizada
```C
#include <stdio.h>
#include <omp.h>
#include <math.h>
static long num_pasos= 100000000;
double paso; 
#define NUM_THREADS 10
void main(){
    int i, nthreads;
    double pi, sum [NUM_THREADS], t1, t2, tiempo;
    paso = 1.0/num_pasos,
    omp_set_num_threads(NUM_THREADS);
    const double startTime = omp_get_wtime();
    t1 = omp_get_wtime();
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

    for (i=0, pi=0.0;i<nthreads;i++){
        pi+=sum[i]*paso;
    }
        t2 = omp_get_wtime();
        tiempo =t2-t1;
        printf("pi = (%lf)\n", pi);
        printf("tomo (%lf) segundos \n", tiempo);
}
```

## Conclusiones



