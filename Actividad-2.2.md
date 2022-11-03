# Actividad 2.2

## Introducción:

Las imágenes en formato BMP (bitmap, mapa de bits) el formato es propiedad de Microsoft y se utiliza en el sistema operativo Windows, para guardar sus imágenes digitales. Este sistema de archivo puede guardar imágenes de 24 bits (millones de colores), 8 bits (256 colores) y menos. Su uso más común es generar imágenes de poco peso y no se aconseja utilizarlo en imágenes recién captadas, sino en imágenes una vez reducidas a los 24 bits.

El método de box blur, también conocido como filtro de caja linear, usualmente se ocupa para aproximar un enfoque Gaussiano, se utiliza para implementarse en imágenes y se obtiene mediante el promedio de los píxeles vecinos de cada píxel en la imagen, dándole así un valor nuevo.

El objetivo de esta práctica es realizar el efecto de desenfoque y de rotación en el eje x para una imagen bmp de tal forma que se generen 20 archivos .bmp que nos permitan realizar un gif. Las primeras 10 imágenes serán la imagen en escala de grises y con 10 distintas escalas de desenfoque en la rotación original, las siguientes 10 serán la imagen en escala de grises, pero con la rotación en x invertida. Para todo este proceso se hará uso de threads para paralelizar las tareas.

## Desarrollo 

Usando dos diferentes imágenes (<700 pixeles por lado y >2000 pixeles por lado) realizar el efecto de desenfoque y rotación de la imagen. 

1. Debe de paralelizar la tarea y compara el tiempo de ejecución con respecto a la tarea realizada sin el uso de threads. 

2. Como resultado de su proceso, debe generar 2 archivos .gif (usando algún servicio en la red), con los archivos generados. 

3. Al menos 20 imágenes dentro de cada .gif.

Se tomó como referencia el código para desenfocar una imagen de la siguiente fuente: https://github.com/CharlieV1lla/Multiprocesadores/tree/master/Efecto%20Blurring

Se crearon 2 métodos, uno llamado blurring que es el que hace el efecto de desenfoque y el otro llamado blurring_inv que también hace el efecto de desenfoque pero con la imagen invertida en el eje x, estos 2 métodos contienen la metodología del programa para desenfocar y son mandados a llamar desde el main con diferente parámetro que representa el desenfoque, para que después en un parallel sections cada sección genere su propio archivo de salida
Todas las pruebas fueron realizadas con 10 threads. 

## Resultados

### Imagen 1 Original (1180x600)

![imagen](https://user-images.githubusercontent.com/100607631/199782509-29500ab3-5453-4d3d-a8bc-57d1810facd7.png)

### Imagen 1 Invertida 

![imagen](https://user-images.githubusercontent.com/100607631/199782808-afc400c0-f931-4ac5-9c86-f715213837c5.png)

Tiempo total en generar las 20 imágenes: 8.563 seg

### Imagen 2 Original (1080x624)

![imagen](https://user-images.githubusercontent.com/100607631/199783617-94eee0f1-31ac-4f98-8bda-a32d8ece8341.png)

### Imagen 2 Invertida 

![imagen](https://user-images.githubusercontent.com/100607631/199783769-d25b5c12-7703-48dd-b5cc-2efb14a64262.png)

Tiempo total en generar las 20 imágenes: 8.615 seg

### Imagen 3 Original (2000x1333)

![imagen](https://user-images.githubusercontent.com/100607631/199784230-1570c628-6c83-45cd-bef4-2212faab2dd5.png)

### Imagen 3 Invertida 

![imagen](https://user-images.githubusercontent.com/100607631/199784422-12e55a0a-80eb-4548-907d-6a68fce85e71.png)

Tiempo total en generar las 20 imágenes: 32.989 seg

### Imagen 4 Original (1080x858)

![imagen](https://user-images.githubusercontent.com/100607631/199784939-fa2ca203-5fe9-48b2-967a-7b3db2023c9a.png)

### Imagen 4 Invertida 

![imagen](https://user-images.githubusercontent.com/100607631/199785316-1bb4302a-2247-4ba2-ae27-c73bea1aef08.png)

Tiempo total en generar las 20 imágenes: 11.607

### Gifs

https://media.giphy.com/media/HpqCZjwll4Xv1OUuW3/giphy.gif

https://media.giphy.com/media/n8Y9zenyuDvsHEq9ou/giphy.gif

## Código

Se paraleliza el proceso de los 20 archivos de salida 

```C
int main(){
 #pragma omp parallel
   {
       #pragma omp sections
       {
//archivos con la imagen desenfocada original, van del nivel de desenfoque 3 al 21
       #pragma omp section
           blurring("blurred1_sample.bmp", 3);
       #pragma omp section
           blurring("blurred2_sample.bmp", 5);
       #pragma omp section
           blurring("blurred3_sample.bmp", 7);
       #pragma omp section
           blurring("blurred4_sample.bmp", 9);
       #pragma omp section
           blurring("blurred5_sample.bmp", 11);
       #pragma omp section
           blurring("blurred6_sample.bmp", 13);
       #pragma omp section
           blurring("blurred7_sample.bmp", 15);
       #pragma omp section
           blurring("blurred8_sample.bmp", 17);
       #pragma omp section
           blurring("blurred9_sample.bmp", 19);
       #pragma omp section
           blurring("blurredI0_sample.bmp", 21);
//archivos con la imagen desenfocada e invertida en el eje x, va del nivel de desenfoque 3 al 21, solo que en el sentido invertido, de mayor a menor desenfoque
       #pragma omp section
           blurring_inv("blurred_inv1_sample.bmp", 21);  
       #pragma omp section
           blurring_inv("blurred_inv2_sample.bmp", 19);
       #pragma omp section
           blurring_inv("blurred_inv3_sample.bmp", 17);
       #pragma omp section
           blurring_inv("blurred_inv4_sample.bmp", 15);
       #pragma omp section
           blurring_inv("blurred_inv5_sample.bmp", 13);
       #pragma omp section
           blurring_inv("blurred_inv6_sample.bmp", 11);
       #pragma omp section
           blurring_inv("blurred_inv7_sample.bmp", 9);
       #pragma omp section
           blurring_inv("blurred_inv8_sample.bmp", 7); 
       #pragma omp section
           blurring_inv("blurred_inv9_sample.bmp", 5);
       #pragma omp section
           blurring_inv("blurred_inv10_sample.bmp", 3);    
       }
   }
 return 0;
}
```
Método para desenfocar la imagen original y convertirla a grises 
```C
void blurring(char outputImageName[], int sizeM){
 FILE *image, *outputImage, *lecturas;
 image = fopen("sample.bmp","rb");                 //Imagen original a transformar
 outputImage = fopen(outputImageName,"wb");      //Imagen transformada
 long ancho;
 long alto;
 unsigned char r, g, b;    //Pixel
 unsigned char* ptr;
 
 unsigned char xx[54];
 long cuenta = 0, anchoR = 0, altoR = 0, anchoM = 0, altoM = 0;
 long sum;
 int iR, jR;
 for(int i = 0; i < 54; i++) {
   xx[i] = fgetc(image);
   fputc(xx[i], outputImage);      //Copia cabecera a nueva imagen
 }
 ancho = (long)xx[20]*65536 + (long)xx[19]*256 + (long)xx[18];
 alto = (long)xx[24]*65536 + (long)xx[23]*256 + (long)xx[22];
 printf("largo img %li\n",alto);
 printf("ancho img %li\n",ancho);
 
 ptr = (unsigned char*)malloc(alto*ancho*3* sizeof(unsigned char));
 omp_set_num_threads(NUM_THREADS);
  
 unsigned char foto[alto][ancho], fotoB[alto][ancho];
 unsigned char pixel;
    for(int i = 0; i < alto; i++){
     for(int j = 0; j < ancho; j++){
       b = fgetc(image);
       g = fgetc(image);
       r = fgetc(image);
 
       pixel = 0.21*r + 0.72*g + 0.07*b;
       foto[i][j] = pixel;
       fotoB[i][j] = pixel;
     }
   }
 
   anchoR = ancho/sizeM;
   altoR = alto/sizeM;
   anchoM = ancho%sizeM;
   altoM = alto%sizeM;
 
   int inicioX,inicioY,cierreX,cierreY,ladoX,ladoY;
   //casi toda la imagen se representa aquí
   for(int i = 0; i < alto; i++){
     //iR=i*sizeM;
     for(int j = 0; j < ancho; j++){
       //jR=j*sizeM;
       if(i < sizeM){
         inicioX = 0;
         cierreX = i+sizeM;
         ladoX = i+sizeM;
       } else if(i >= alto-sizeM){
         inicioX = i-sizeM;
         cierreX = alto;
         ladoX = alto-i+sizeM;
       }else{
         inicioX = i-sizeM;
         cierreX = i+sizeM;
         ladoX = sizeM*2+1;
       }
  
       if(j < sizeM){
         inicioY = 0;
         cierreY = j+sizeM;
         ladoY = j+sizeM;
       }else if(j >= ancho-sizeM){
         inicioY = j-sizeM;
         cierreY = ancho;
         ladoY = ancho-j+sizeM;
       }else{
         inicioY = j-sizeM;
         cierreY = j+sizeM;
         ladoY = sizeM*2+1;
       }
       sum = 0;
       for(int x = inicioX; x < cierreX; x++){
         for(int y = inicioY; y < cierreY; y++){
           sum += foto[x][y];
         }
       }
       sum = sum/(ladoX*ladoY);
       fotoB[i][j] = sum;
     }
   }
 
 //asignacion a imagen
 cuenta = 0;
 for(int i = 0; i < alto; i++){
   for(int j = 0; j < ancho; j++){
     ptr[cuenta] = fotoB[i][j]; //b
     ptr[cuenta+1] = fotoB[i][j]; //g
     ptr[cuenta+2] = fotoB[i][j]; //r
     cuenta++;
   }
 }      
 
 //Grises
 const double startTime = omp_get_wtime();
 #pragma omp parallel
 {
   #pragma omp for schedule(dynamic)
   for (int i = 0; i < alto*ancho; ++i) {
     fputc(ptr[i], outputImage);
     fputc(ptr[i+1], outputImage);
     fputc(ptr[i+2], outputImage);
   }
 }
 
 const double endTime = omp_get_wtime();
 free(ptr);
 fclose(image);
 fclose(outputImage);
 printf("Tiempo= %f\n", endTime-startTime);
}
```

Método para desenfocar la imagen original, convertirla a grises e invertirla en el eje x. Donde sizeM se pasa como el parámetro que indica el tamaño de la matriz que se usará para el nivel de desenfoque

```C
void blurring_inv(char outputImageName[], int sizeM){
 FILE *image, *outputImage, *lecturas;
 image = fopen("sample.bmp","rb");                 //Imagen original a transformar
 outputImage = fopen(outputImageName,"wb");      //Imagen transformada
 long ancho;
 long alto;
 unsigned char r, g, b;    //Pixel
 unsigned char* ptr;
 
 unsigned char xx[54];
 long cuenta = 0, anchoR = 0, altoR = 0, anchoM = 0, altoM = 0;
 long sum;
 int iR, jR;
 for(int i = 0; i < 54; i++) {
   xx[i] = fgetc(image);
   fputc(xx[i], outputImage);      //Copia cabecera a nueva imagen
 }
 ancho = (long)xx[20]*65536 + (long)xx[19]*256 + (long)xx[18];
 alto = (long)xx[24]*65536 + (long)xx[23]*256 + (long)xx[22];
 printf("largo img %li\n",alto);
 printf("ancho img %li\n",ancho);
 
 ptr = (unsigned char*)malloc(alto*ancho*3* sizeof(unsigned char));
 omp_set_num_threads(NUM_THREADS);
  
 unsigned char foto[alto][ancho], fotoB[alto][ancho];
 unsigned char pixel;
    for(int i = 0; i < alto; i++){
     for(int j = 0; j < ancho; j++){
       b = fgetc(image);
       g = fgetc(image);
       r = fgetc(image);
 
       pixel = 0.21*r + 0.72*g + 0.07*b;
       foto[i][j] = pixel;
       fotoB[i][j] = pixel;
     }
   }
 
   anchoR = ancho/sizeM;
   altoR = alto/sizeM;
   anchoM = ancho%sizeM;
   altoM = alto%sizeM;
 
   int inicioX,inicioY,cierreX,cierreY,ladoX,ladoY;

   for(int i = alto; i > 0; i--){
     //iR=i*sizeM;
     for(int j = ancho; j > 0; j--){
       //jR=j*sizeM;
       if(i < sizeM){
         inicioX = alto;
         cierreX = 0;
         ladoX = i+sizeM;
       } else if(i >= alto-sizeM){
         inicioX = i+sizeM;
         cierreX = 0;
         ladoX = alto-i+sizeM;
       }else{
         inicioX = i-sizeM;
         cierreX = i+sizeM;
         ladoX = sizeM*2+1;
       }
  
       if(j < sizeM){
         inicioY = ancho;
         cierreY = j+sizeM;
         ladoY = j+sizeM;
       }else if(j >= ancho-sizeM){
         inicioY = j-sizeM;
         cierreY = ancho;
         ladoY = ancho-j+sizeM;
       }else{
         inicioY = j-sizeM;
         cierreY = j+sizeM;
         ladoY = sizeM*2+1;
       }
       sum = 0;
       for(int x = inicioX; x < cierreX; x++){
         for(int y = inicioY; y < cierreY; y++){
           sum += foto[x][y];
         }
       }
       sum = sum/(ladoX*ladoY);
       fotoB[i][j] = sum;
     }
   }
 
 //asignacion a imagen
 cuenta = 0;
 
 for(int i = 0; i<alto ; i++){
   for(int j = 0; j<ancho; j++){
//aquí se hace la inversión de la imagen
     ptr[cuenta] = fotoB[i][ancho-j]; //b
     ptr[cuenta+1] = fotoB[i][ancho-j]; //g
     ptr[cuenta+2] = fotoB[i][ancho-j]; //r
     cuenta++;
   }
 }      
              
 // Convierte la imagen a escala de grises
 const double startTime = omp_get_wtime();
 #pragma omp parallel
 {
   #pragma omp for schedule(dynamic)
   for (int i = 0; i < alto*ancho; ++i) {
     fputc(ptr[i], outputImage);
     fputc(ptr[i+1], outputImage);
     fputc(ptr[i+2], outputImage);
   }
 }
 
 const double endTime = omp_get_wtime();
 free(ptr);
 fclose(image);
 fclose(outputImage);
 printf("Tiempo para imagen invertida = %f\n", endTime-startTime);
}
```
## Conclusiones

Se puede observar que las imágenes hicieron el desenfoque deseado, y se hace el degradado conforme se aumenta el valor de la matriz, en las primeras 10 imágenes, para las siguientes imágenes se hace el mismo desenfoque, con los mismos valores, pero ahora la imagen está reflejada en el eje x.

La imagen que más tardó fue la 3era, podríamos suponer que es debido a que la imagen es más minuciosa y tiene más detalles que las demás y debido a que repite el proceso 20 veces, tarda más frente a las demás imágenes, aún cuando todas comparten el mismo número de threads.



