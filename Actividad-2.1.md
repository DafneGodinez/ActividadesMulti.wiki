# Actividad 2.1

## Introducción

Las imágenes en formato BMP (bitmap, mapa de bits) el formato es propiedad de Microsoft y se utiliza en el sistema operativo Windows, para guardar sus imágenes digitales. Este sistema de archivo puede guardar imágenes de 24 bits (millones de colores), 8 bits (256 colores) y menos. Su uso más común es generar imágenes de poco peso y no se aconseja utilizarlo en imágenes recién captadas, sino en imágenes una vez reducidas a los 24 bits.

## Desarollo 
Desarrollar un programa en C que a través de threads permita cambiar una imagen a color en escala de grises además de:
 
1. Invertir con respecto a la horizontal 

2. Vertical de la imagen. 

Como evidencia de la actividad deberá entregar un reporte de los detalles de su experimento para una imagen .bmp normal (700x700) y gran formato (más de 2000 pixeles en ancho o alto). Use malloc para mejorar el tiempo de ejecución de su programa

## Resultados

![imagen](https://user-images.githubusercontent.com/100607631/200037487-712caf0c-b865-4c4f-964a-c5e58ac48fa9.png)

## Código 

Método que hace el cambio a escala en grises 

```C
```

Método que hace la rotación en X 

```C
```

Método que hace la rotación en Y

```C
```

Método principal

```C
```

## Conclusiones

Al cambiar la imagen a escala de grises, vemos que se mantiene la imagen y solo cambia la escala de colores, pero vemos que cuando se paraleliza, la imagen se comienza a distorsionar, y se observa que a mayor número de threads, mayor distorsión se ve, esto se debe al orden en que van atendiendo los threads conforme se van ejecutando, así que no siempre se tomaría como opción, pues la imagen no se leería de la mejor manera.

