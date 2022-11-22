# PROYECTO FINAL 

### Objetivo

Usar algun servicio de cómputo en la nube que permita usar como sistema operativo linux. 

En el servidor creado desarrolle todas las actividades que se realizaron durante el curso en las que está involucrado OpenMP  (actividades 1.3, 1.4, 1.5, 2.1 y 2.2) y ejecutelas. Compare los resultados de su equipo, con respecto al servidor que tiene en operación.

### Pasos para configurar el servidor en la nube:

1. Crear una cuenta en _Google Cloud_ en mi caso utilicé la del Tec  
2. Llenar el formulario con los datos que pide, como el país, aceptar los términos y condiciones, tipo de cuenta, nombre y dirección, y el tipo de pago registrando una tarjeta de crédito/débito 
3. Después creamos una nueva instancia de VM, seleccionamos las características que le queramos dar a nuestra VM 
- Para mi caso, la máquina tiene el SO Centos8, tiene 20 GB de disco de arranque, 4 GB de RAM y 2 núcleos
4. Para poder acceder a la máquina virtual tenemos que hacerlo a través de SSH, como se muestra en la imagen:

![imagen](https://user-images.githubusercontent.com/100607631/201408130-ec177392-4fcd-43be-9966-ca6b16b04b35.png)

![imagen](https://user-images.githubusercontent.com/100607631/201408190-3c611376-f7aa-4e99-ad52-1134112e4af6.png)

![imagen](https://user-images.githubusercontent.com/100607631/201408233-bb2c34ed-14c9-4ae3-9555-68eb8be11e99.png)

5. Como siguiente paso tenemos que instalar gcc en la VM para poder correr los códigos, también instalaremos el editor nano para poder hacer los cambios en algunos códigos 

- Para instalar gcc usamos el comando:
 ``sudo dnf group install "Development Tools"``

Este comando contiene distintas herramientas, entre ellas el compilador de C

![imagen](https://user-images.githubusercontent.com/100607631/200646433-64325b19-58fb-409a-b059-7696cdd4e4ef.png)

- Indicamos que sí las descargue los paquetes
![imagen](https://user-images.githubusercontent.com/100607631/200646595-f82123b5-397b-404d-91be-71c9de7b868c.png)

- Se completó la instalación 

![imagen](https://user-images.githubusercontent.com/100607631/200646979-03016213-659e-44ff-b2d3-8072c068d4b8.png)

- Para instalar nano usamos el comando ``sudo yum install -y nano``

![imagen](https://user-images.githubusercontent.com/100607631/200647214-a72db2a9-8b86-45be-80c3-48542aa9a4d1.png)

5. Después de haber instalado estas herramientas, ahora clonaremos el repositorio donde están los códigos de las actividades y así ejecutarlas en la VM

## ACTIVIDAD 1.3
 
### Objetivo

Ejecutar el código de muestra ("Procesadores multiples en accion") con 3, 6, 9, 12, 15 y 18 threads. Para cada caso, ejecute el programa al menos 15 veces. 

### Con 3 threads 

![imagen](https://user-images.githubusercontent.com/100607631/203144170-f39a3021-15a2-4e68-a1a2-82ba9083f640.png)

Comparación de aleatoriedad en el primer hilo que atiende:

![imagen](https://user-images.githubusercontent.com/100607631/203149153-8214fda8-1e89-4c8d-8380-bd1504d15d80.png)

### Con 6 threads 

![imagen](https://user-images.githubusercontent.com/100607631/203144251-9a124603-305b-4217-96ca-a5c0de89c5df.png)

Comparación de aleatoriedad en el primer hilo que atiende:

![imagen](https://user-images.githubusercontent.com/100607631/203149325-fc40d835-b580-461a-bbe4-e21bb3095226.png)


### Con 9 threads 

![imagen](https://user-images.githubusercontent.com/100607631/203144329-ea4dba44-6042-426c-aa65-71a825aefc34.png)

Comparación de aleatoriedad en el primer hilo que atiende:

![imagen](https://user-images.githubusercontent.com/100607631/203149498-4a1268e0-590c-492d-bf11-d55f3c2c37d1.png)

### Con 12 threads 

![imagen](https://user-images.githubusercontent.com/100607631/203144439-602a8858-ad51-4d3a-988a-f5759b3c1831.png)

Comparación de aleatoriedad en el primer hilo que atiende:

![imagen](https://user-images.githubusercontent.com/100607631/203149594-372efa55-b3b2-49cd-987b-4f069c34a3ad.png)

### Con 15 threads 

![imagen](https://user-images.githubusercontent.com/100607631/203144504-b7bf03e8-32e1-4041-a84c-a75b67ef7e13.png)

Comparación de aleatoriedad en el primer hilo que atiende:

![imagen](https://user-images.githubusercontent.com/100607631/203149692-d4ab9ed9-a65c-4788-bad6-47ff7bc567a4.png)

### Con 18 threads 

![imagen](https://user-images.githubusercontent.com/100607631/203144580-33b4ea8a-b844-4f77-9757-6292e914097e.png)

Comparación de aleatoriedad en el primer hilo que atiende:

![imagen](https://user-images.githubusercontent.com/100607631/203149822-be7f1a6e-538a-48aa-a817-021b5745d0c7.png)

## ACTIVIDAD 1.4 

### Objetivo 

Usando el programa del área bajo la curva, determinar el número de threads óptimo para el cálculo de la solución con el mayor número de puntos que permita la arquitectura de su procesador. Mostrar una gráfica que permita observar cómo determinó su resultado y la selección de número de threads en cada prueba. 

![imagen](https://user-images.githubusercontent.com/100607631/203184075-1ba9ff37-7ec8-4e71-9d58-577b82b087d7.png)

Gráficas:

![imagen](https://user-images.githubusercontent.com/100607631/203184346-57704e40-42f2-41fa-a674-eb7c72b3f8f2.png)

En las siguientes gráficas se observa el comportamiento de la PC y de la VM, podemos observar que la VM tuvo una menor variación en los tiempos, por otra parte, en la PC se observa un poco más como fluctúan los valores.

En la PC el número de threads con el que hace menos tiempo, es decir, el número óptimo, es de 200, y del lado de la VM de 230
 
## ACTIVIDAD 1.5 


### Objetivo 

Desarrollar los programas necesarios para medir:

- Velocidad de lecto-escritura de la memoria RAM de su equipo mediante threads en comparación con la cache

- Velocidad de lecto-escritura del disco duro de su equipo mediante threads en comparación con la cache

- La operación matemática(exponencial, potencia, trigonométrica, etc.) más lenta en comparación con la suma.

Para todos los programas y pruebas, el número de threads usado fue de 6

La siguiente tabla muestra los tiempos de ejecución comparando mi computadora con la VM en la nube

![imagen](https://user-images.githubusercontent.com/100607631/203255049-b54f42fa-58cd-42ec-82e2-cb3da4b44887.png)

Al comparar los tiempos entre la memorias y las computadoras tenemos que:

### RAM VS CACHÉ

![imagen](https://user-images.githubusercontent.com/100607631/203263408-357ed33e-714a-45d8-9f2a-e74f4f20b662.png)

La memoria RAM es más rápida en ambos casos, y entre la PC y la VM, es más rápida la VM

### DISCO DURO VS CACHÉ

![imagen](https://user-images.githubusercontent.com/100607631/203263502-811e6117-dabf-4dff-aa2a-196cdb0580b2.png)

Para este segundo caso, en el disco duro fue más rápido que en la memoria caché, y la VM sigue siendo la más rápida

### Operación más rápida 

![imagen](https://user-images.githubusercontent.com/100607631/203262671-3836a691-132f-44de-ba6d-6e4f4f1e75c8.png)

La operación más rápida en la PC fue la exponencial, y la más lenta fue la de la función cotangente. Por otro lado vemos que en la VM se comportan de manera inversa, la exponencial es la más lenta y la de la función cotangente la más rápida.

## ACTIVIDAD 2.1

### Objetivo 

Desarrollar un programa que a través de threads permite cambiar una imagen de color en escala de grises además de a)invertir con respecto a la horizontal y b) vertical de la imagen.

Para las pruebas tanto en la PC como en la VM, se usaron 20 threads

A continuación se presenta una tabla comparando los tiempos que cada programa se tomó en la PC y en la VM

En la PC:

![imagen](https://user-images.githubusercontent.com/100607631/203274693-c3ea658d-cffb-4201-b382-128172ef3844.png)

Se generaron las imágenes de cada prueba

En la VM:

![imagen](https://user-images.githubusercontent.com/100607631/203270723-f8129619-8646-4d99-aad0-78e0586c7844.png)

Podemos ver que los archivos se generaron

Con el botón de descarga podemos descargar los archivos que se generaron, colocamos la ruta absoluta y el archivo se descarga

![imagen](https://user-images.githubusercontent.com/100607631/203271159-a9002a80-dace-464d-ad55-617e103f59f0.png)

![imagen](https://user-images.githubusercontent.com/100607631/203271507-06e63fcf-31f0-42d0-8b94-d8f4290545c1.png)

![imagen](https://user-images.githubusercontent.com/100607631/203271811-32653cc0-60e2-4eda-8e71-05b26174180d.png)

Y comprobamos que efectivamente las imágenes se generaron correctamente

![imagen](https://user-images.githubusercontent.com/100607631/203272086-01040686-5cde-4ff9-be16-ca42729d452d.png)

![imagen](https://user-images.githubusercontent.com/100607631/203273294-4672214c-27c2-42aa-bbff-ad90174094a3.png)

![imagen](https://user-images.githubusercontent.com/100607631/203273970-b3ea763b-d0a4-4efb-9119-ada285040567.png)

De esta manera podemos ir revisando uno a uno los archivos 

## ACTIVIDAD 2.2 

### Objetivo

Usando dos diferentes imágenes realizar el efecto de desenfoque y rotación de la imagen, paralelizar la tarea. Como resultado del proceso, debe generar 2 archivos .gif con los archivos generados

Para esta actividad el número de threads empleados fue de 10, tanto en la PC como en la VM

En la PC:

![imagen](https://user-images.githubusercontent.com/100607631/203288938-9549b800-1461-422f-9d29-1b430a7947e2.png)

Podemos observar que los archivos .bmp con el efecto de desenfoque y la rotación, fueron generados para las 2 imágenes probadas

En la VM: 

![imagen](https://user-images.githubusercontent.com/100607631/203288587-d9c25919-8248-44a1-8114-e93df94f7f34.png)

Se puede observar que también se generaron los archivos .bmp de cada imagen de ejemplo 

A continuación se muestra la tabla que compara los tiempos de ejecución en 2 imágenes, tanto en la PC como en la VM 

![imagen](https://user-images.githubusercontent.com/100607631/203289380-8efff710-e80c-41b5-a8b2-2cdb1589b9de.png)

En la primera imagen podemos observar que la PC tiene mejores tiempo de ejecución que la VM, por poco, pero se observa una diferencia consoderable. 

Por otro lado en la segunda imagen ocurre algo similar, solo que ahora la aproximación es más cercana, la VM mejora los tiempos, y ahora es muy poca la diferencia contra la PC

De la misma manera que en la actividad pasada, podemos descargar las imágenes generadas para comprobar que el programa se ejecutó correctamente:

![imagen](https://user-images.githubusercontent.com/100607631/203295688-8d9e0ace-c023-4ab7-b8f3-159829bf3c6f.png)

![imagen](https://user-images.githubusercontent.com/100607631/203296317-21422484-92f1-46d9-87a0-81cfbf81685d.png)

GIFs:

https://media.giphy.com/media/HpqCZjwll4Xv1OUuW3/giphy.gif

https://media.giphy.com/media/n8Y9zenyuDvsHEq9ou/giphy.gif

![dogs](https://user-images.githubusercontent.com/100607631/199837203-f8cb9a83-857d-41cc-be49-c0257434d490.gif)


## Conclusiones

Durante la mayoría de las actividades mi computadora demostró ser bastante mejor en el rendimiento en cuanto a los tiempos a comparación de cómo lo fue en la VM. Se esperaba que fuera el caso completamente contrario, y aunque hay factores que influyen, al final, observamos que al tener programas paralelizados, no se garantizaba un mejor rendimiento. Creo que fue una buena manera en que pudimos comparar en 2 diferentes máquinas y analizar el comportamiento de distintas funciones y programas.



