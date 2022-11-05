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

- Exponencial 

![imagen](https://user-images.githubusercontent.com/100607631/199833289-3327dbe6-8f9c-456f-9973-3617a598e52a.png)

- Seno 

![imagen](https://user-images.githubusercontent.com/100607631/199833471-b68ed4fb-0217-453d-8fc8-654748c2f616.png)

- Coseno

![imagen](https://user-images.githubusercontent.com/100607631/199833588-4829f393-a107-4b16-a132-8ef7f82dcda4.png)

- Tangente 

![imagen](https://user-images.githubusercontent.com/100607631/199833658-52c48ca8-2cef-4f45-bac4-07d5907a80c5.png)

- ArcTangente

![imagen](https://user-images.githubusercontent.com/100607631/199833755-70641317-e537-4d68-9a01-1f70b81e627b.png)

- Potencia

![imagen](https://user-images.githubusercontent.com/100607631/199833848-d6dd4578-21cb-4359-89f4-3194df01264a.png)

La operación más lenta entre euler y las antes presentadas, sigue siendo euler y luego la función de seno

## Código 

### euler.c

Este código usa el método de euler para resolver una ecuación y genera 5 archivos txt con los registros. El código ya está paralelizado

Este mismo código es el que se uso para probar las demás funciones, como la de seno, coseno, tangente, etc.

```C
#include <stdio.h>
#include <omp.h>
#include <math.h>
#define NUM_THREADS 4

//trabaja en disco duro

   FILE *fptr;
   FILE *fptr1;
   FILE *fptr2;
   FILE *fptr3;
   FILE *fptr4;
   FILE *fptr5;
void iteracion(long N,FILE *x);

double sum [NUM_THREADS], result;

int main()
{  
  
  omp_set_num_threads(NUM_THREADS);


   fptr=fopen("Euler_n_0.txt","w");
   fptr1=fopen("Euler_n_1.txt","w");
   fptr2=fopen("Euler_n_2.txt","w");
   fptr3=fopen("Euler_n_3.txt","w");

 double t1 = omp_get_wtime();
 
   #pragma omp parallel
{   
   
     #pragma omp sections
    {
       #pragma omp section
         (void)iteracion(250000,fptr);
       #pragma omp section
         (void)iteracion(250000,fptr1);
       #pragma omp section
         (void)iteracion(250000,fptr2);
       #pragma omp section
         (void)iteracion(250000,fptr3);
   }
}  
  double t2 = omp_get_wtime();
  printf("tomo (%lf) segundos\n",(t2-t1));
   fclose(fptr);
   fclose(fptr1);
   fclose(fptr2);
   fclose(fptr3);

   return (0);}
void iteracion(long N, FILE *x)
{
      int i;

      for(i=0;i<N;i++){
        
          result = sum[i]* (1/N);
         } 
         printf("Resultado: %lf", result);
         }
```

Usamos el método de euler pero ahora usando arreglos, de igual manera paralelizado, pero no genera archivos con los resultados, los muestra
### euler_array.c
```C
#include <stdio.h>
#include <omp.h>
#include <math.h>
#define NUM_THREADS 6

double iteracion(long N);

int main(){

    omp_set_num_threads(NUM_THREADS);

    double t1,t2; 
    double e1,e2,e3,e4,e5,e6;

    t1 = omp_get_wtime();

    #pragma omp parallel
    {    
     #pragma omp sections
    {
       #pragma omp section
         e1 = (double)iteracion(50000);
       #pragma omp section
         e2 = (double)iteracion(50000);
       #pragma omp section
         e3 = (double)iteracion(50000);
       #pragma omp section
         e4 = (double)iteracion(50000);
       #pragma omp section
         e5 = (double)iteracion(50000);
       #pragma omp section
         e6 = (double)iteracion(50000);
    }
}   
    t2 = omp_get_wtime();

    printf("e1: %f\n",e1);
    printf("e2: %f\n",e2);
    printf("e3: %f\n",e3);
    printf("e4: %f\n",e4);
    printf("e5: %f\n",e5);
    printf("e6: %f\n",e6);

    printf("tomo (%f) segundos\n",(t2-t1));
    
    return (0);
    
}
double iteracion(long N){

    printf("Numero de pasos:%ld Atendido por thread:%d\n", N, omp_get_thread_num());

    double h,ab;
    double t[N],w[N];
    double w0=0.5,a=0,b=2;
    int i;

    h=(b-a)/N;
    w[0] = w0;
    t[0] = a;
    for(i=0;i<N;i++){
        t[i]=a+(h*i);
        w[i]=w[i-1]+h*(1+t[i-1]*t[i-1]-w[i-1]);
    }
    return w[N-1];
}
```

Código para calcular pi usando sumas, el código es sin paralelismo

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

Código para calcular pi mediante sumas, pero ya haciendo uso del paralelismo

### suma_threads.c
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

Podemos observar que en el primer inciso la memoria caché es un poco más lenta, en el segundo inciso la memoria caché es la que tiene un mejor tiempo, mejor que el de las otras memorias; este debería ser el comportamiento de la caché delante de las otras memorias, mientras más pequeña la memoria caché sea, mejor rendimiento tendrá en comparación a las otras.

Por otra parte, vemos que el programa de euler es el que contiene las operaciones matemáticas más lentas, tiene un tiempo un poco mayor a las otras, las demás operaciones oscilan más o menos en el mismo rango de tiempo, la segunda operación más lenta es la de la función seno




