# Objetivo

* Se agrega algoritmo de puntaje de busqueda
* Se crea 2 notificaciones tanto para cuando le dan Like a una mascota como para cuando aceptan tu solicitud de adopcion.
* En la pantalla de busqueda de adopcion se agrega la rueda de % de match.

![image](https://github.com/user-attachments/assets/1133bfc1-7a79-4742-b888-cc95cf41bd52)

## Busqueda adopcion
Se muestran los perfiles de las mascotas según nuestro algoritmo de busqueda el cual evalua los siguientes atributos:

* Distancia - Principal atributo que mas suma puntaje.
* Edad - Le damos prioridad a las mascotas adultas.
* Tamaño - Segun el hogar de la persona y tamaño de la mascota, es decir, mascotas chicas para cualquier hogar y las grandes para lugares mas amplios.

Con este calculo se reordenan las mascotas segun su puntaje de match.

Cuando le damos like a una mascota se dispara una notificación.

## Ver mis adopciones 

Cuando aceptamos una solicitud de adopción se dispara una notificación.