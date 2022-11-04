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

Con 20 threads 

![imagen](https://user-images.githubusercontent.com/100607631/200090558-dde0aa2e-398e-4c32-930b-db196c5d19f4.png)

Con 20 threads

![imagen](https://user-images.githubusercontent.com/100607631/200089090-d5240f42-889d-4198-8cb0-0c62dcf815cc.png)

Con 20 threads

![imagen](https://user-images.githubusercontent.com/100607631/200090424-f8faaa31-507b-406b-9ed9-ed60287e0225.png)


## Código 

Método que hace el cambio a escala en grises 

```C
void GrayScale(){
    // Obtiene el número de threads
    omp_set_num_threads(NUM_THREADS);
    // Declare pointers for image & new image
    FILE *image, *outputImage, *lecturas;
  int row, col;
  image = fopen("2.bmp", "rb");        // Imagen original a transformar
  outputImage = fopen("2_gray.bmp", "wb"); // Imagen transformada
  long ancho;
  int counter = 0;
  long alto;
    int nthreads;

    unsigned char r, g, b;               //Pixel

    // Read first 54 header's line and move img memory counter
    unsigned char xx[54];
    for(int i=0; i<54; i++){
        xx[i] = fgetc(image);
        fputc(xx[i], outputImage);   //Copia cabecera a nueva imagen
    }

    // Calculate the width & height of the original image    
    ancho = (long)xx[20]*65536 + (long)xx[19]*256 + (long)xx[18];
    alto = (long)xx[24]*65536 + (long)xx[23]*256 + (long)xx[22];
    long n = ancho * alto * 3;
    // printf("n %li\n", n);

    // Measure initial time (startTime)
	const double startTime = omp_get_wtime();

    // Convert original img to gray scale
    nthreads = omp_get_num_threads();
    #pragma omp parallel for      
        for (int i = 0; i < n; i++){
        //while(!feof(image)){                                        //Grises
            b = fgetc(image);
            g = fgetc(image);
            r = fgetc(image);
            
            // Create new pixel in gray scale
            unsigned char pixel = 0.21*r + 0.72*g + 0.07*b;
            fputc(pixel, outputImage);  //b
            fputc(pixel, outputImage);  //g
            fputc(pixel, outputImage);  //r
        }

    // Measure final time (endTime)
	const double endTime = omp_get_wtime();

	// Print how much time did it take
	printf("Tiempo imagen gris = %f\n", endTime-startTime);

    // Close original image
    fclose(image);
    // Close new image
    fclose(outputImage);
}
```

Método que hace la rotación en X 

```C
void VerticalRotation()
{
  FILE *image, *outputImage, *lecturas;
  int row, col;
  image = fopen("2.bmp", "rb");        // Imagen original a transformar
  outputImage = fopen("2_rotated.bmp", "wb"); // Imagen transformada
  long ancho;
  int counter = 0;
  long alto;
  unsigned char r, g, b, Pixel, Pixel1, Pixel2, Pixel3; // Pixel
  // unsigned char* ptr;
  unsigned char xx[54];

  for (int i = 0; i < 54; i++)
  {
    xx[i] = fgetc(image);
    fputc(xx[i], outputImage); // Copia cabecera a nueva imagen
  }

  ancho = (long)xx[20] * 65536 + (long)xx[19] * 256 + (long)xx[18];
  alto = (long)xx[24] * 65536 + (long)xx[23] * 256 + (long)xx[22];
  printf("largo img %li\n", alto);
  printf("ancho img %li\n", ancho);

  // Guarda la imagen en una matriz paa hacer la inversión
  unsigned char mat[ancho * 3][alto];


#pragma omp for schedule(static)
  for (row = 0; row < alto; row++)
  {
    for (col = 0; col < ancho * 3; col = col + 3)
    {
      b = fgetc(image);
      g = fgetc(image);
      r = fgetc(image);

      unsigned char pixel = 0.21 * r + 0.72 * g + 0.07 * b;

      mat[col][row] = pixel;
      mat[col + 1][row] = pixel;
      mat[col + 2][row] = pixel;
    }
  }
#pragma omp for schedule(static) 
  for (row = alto; row > 0; row--)
  {
    for (col = 0; col < ancho * 3; col++)
    {
      Pixel = mat[col][row];
      fputc(Pixel, outputImage);
      counter++;
    }
  }

  printf("%d\n", counter);

  fclose(image);
  fclose(outputImage);
}
```

Método que hace la rotación en Y

```C
void HorizontalRotation()
{
  FILE *image, *outputImage, *lecturas;
  int row, col;
  image = fopen("2.bmp", "rb");        // Imagen original a transformar
  outputImage = fopen("2_hrotated.bmp", "wb"); // Imagen transformada
  long ancho;
  int counter = 0;
  long alto;
  unsigned char r, g, b, Pixel, Pixel1, Pixel2, Pixel3; // Pixel
  // unsigned char* ptr;
  unsigned char xx[54];
  for (int i = 0; i < 54; i++)
  {
    xx[i] = fgetc(image);
    fputc(xx[i], outputImage); // Copia cabecera a nueva imagen
  }
  ancho = (long)xx[20] * 65536 + (long)xx[19] * 256 + (long)xx[18];
  alto = (long)xx[24] * 65536 + (long)xx[23] * 256 + (long)xx[22];
  printf("largo img %li\n", alto);
  printf("ancho img %li\n", ancho);

  //unsigned char threshold = 100;

  // Guardar imagen en una matriz
  unsigned char mat[ancho * 3][alto];

#pragma omp for schedule(static) 
  for (row = 0; row < alto; row++)
  {
    for (col = 0; col < ancho * 3; col = col + 3)
    {
      b = fgetc(image);
      g = fgetc(image);
      r = fgetc(image);

      unsigned char pixel = 0.21 * r + 0.72 * g + 0.07 * b;

      mat[col][row] = pixel;
      mat[col + 1][row] = pixel;
      mat[col + 2][row] = pixel;
    }
  }

#pragma omp for schedule(static) 
  for (row = 0; row < alto; row++)
  {
    for (col = ancho * 3; col > 0; col--)
    {
      Pixel = mat[col][row];
      fputc(Pixel, outputImage);
      counter++;
    }
  }

  printf("%d\n", counter);

  fclose(image);
  fclose(outputImage);
}
```

Método principal

```C
int main()
{

  double start;
  double end;
  start = omp_get_wtime();

  omp_set_num_threads(NUM_THREADS);
  HorizontalRotation();
  VerticalRotation();
  GrayScale();


  end = omp_get_wtime();
  printf("Tardó %f seg\n", end - start);
  return 0;
}
```

## Conclusiones

Al cambiar la imagen a escala de grises, vemos que se mantiene la imagen y solo cambia la escala de colores, pero vemos que cuando se paraleliza, la imagen se comienza a distorsionar, y se observa que a mayor número de threads, mayor distorsión se ve, esto se debe al orden en que van atendiendo los threads conforme se van ejecutando, así que no siempre se tomaría como opción, pues la imagen no se leería de la mejor manera.

