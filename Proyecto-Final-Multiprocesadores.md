# PROYECTO FINAL 

### Objetivo

Usar algun servicio de cómputo en la nube que permita usar como sistema operativo linux. 

En el servidor creado desarrolle todas las actividades que se realizaron durante el curso en las que está involucrado OpenMP  (actividades 1.3, 1.4, 1.5, 2.1 y 2.2) y ejecutelas. Compare los resultados de su equipo, con respecto al servidor que tiene en operación.

### Pasos para configurar el servidor en la nube:

1. Crear una cuenta en _Google Cloud_ en mi caso utilicé la del Tec  
2. Llenar el formulario con los datos que pide, como el país, aceptar los términos y condiciones, tipo de cuenta, nombre y dirección, y el tipo de pago registrando una tarjeta de crédito/débito 
3. Después creamos una nueva instancia de VM, seleccionamos las características que le queramos dar a nuestra VM 
- Para mi caso, la máquina tiene el SO Centos8 y tiene 20 GB de disco de arranque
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

### Con 3 threads 

En la computadora: 


En el servidor:

### Con 6 threads 

En la computadora: 

En el servidor:

### Con 9 threads 

En la computadora: 

En el servidor:

### Con 12 threads 

En la computadora: 

En el servidor:

### Con 15 threads 

En la computadora: 

En el servidor:

### Con 18 threads 

En la computadora: 

En el servidor:

## ACTIVIDAD 1.4 

Actividad en computadora: 

Actividad en el servidor en la nube:

## ACTIVIDAD 1.5 

Actividad en computadora: 

Actividad en el servidor en la nube:

## ACTIVIDAD 2.1 

Actividad en computadora: 

Actividad en el servidor en la nube:

## ACTIVIDAD 2.2 

Actividad en computadora: 

Actividad en el servidor en la nube:
