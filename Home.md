## Proyecto Sistemas Embebidos 2022-1 : Control de Acceso para Laboratorios
# Descripción
Como primer idea se plantea un sistema para acceder a un laboratorio. Se tienen como condiciones que el acceso sea por medio del carnet universitario, donde al acercar el carnet al dispositivo que se diseñara, este desbloqueará la puerta y mostrara los datos en pantalla de la persona que desea ingresar al laboratorio. Este dispositivo activara y desactivara un electroimán que será el encargado de mantener la puerta bloqueada.

## Objetivos

* Diseñar y montar un sistema el cual permite o deniegue el acceso (a un laboratorio), lo informe a la persona que solicita el acceso y lo registre en un dispositivo externo de forma inalámbrica.
* Implementar un sistema de registro en el cual se consignen, quienes tienen autorización de ingresar.
* Implementar un sistema alternante de alimentación, con el cual el dispositivo se alimente principalmente de la red eléctrica y en caso de apagón pasar a una alimentación independiente dada por una batería.
* De forma opcional, debido a pandemia, realizar el conteo de entradas y salidas para estimar el numero de personas en el laboratorio, y bloquearse en caso de llegar o superar el a foro máximo.

## Alcance

* Entablar conexión (Wifi o BlueTooth) entre el sistema de la puerta y algún dispositivo de almacenamiento y procesamiento (Computador), para mantener una comunicación unidireccional (De la puerta al dispositivo de almacenamiento) para el registro de accesos.
* Por lo menos, guardar el acceso de los encargados mas importantes del laboratorio, en la memoria del sistema de la puerta.
* Informarle al usuario inmediatamente, si esta autorizado o no para acceder al laboratorio

# Referencias