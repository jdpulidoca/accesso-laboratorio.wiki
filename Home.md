## Proyecto Sistemas Embebidos 2022-1 : Control de Acceso para Laboratorios

<p align="center">
  <img src="https://github.com/jdpulidoca/accesso-laboratorio/blob/main/Documentacion/Imagenes/Brochure.jpg" width="700" title="Pantalla LCD">
</p>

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

[1] Koyanagi Fernando, ESP32 With RFID: Access Control, Instructables Circuits. [En linea]: https://www.instructables.com/ESP32-With-RFID-Access-Control/

[2] Simple Projects, Interfacing Arduino with I2C LCD, Simple Projects, 2018. [En linea]: https://simple-circuit.com/arduino-i2c-lcd-pcf8574/

[3] Llamas Luis, ADAPTAR 3.3V A 5V (Y VICEVERSA) EN ARDUINO CON LEVEL SHIFTER, LuisLlamas, 2018. [En linea]: https://www.luisllamas.es/arduino-level-shifter/

[4] EasyEDA, Modulo regulador de voltaje +12v a +5v Resources, EasyEDA. [En linea]: https://easyeda.com/module/Modulo_regulador_de_voltaje_12v_a_5v-5e65fd3ee0804f198c04455e81b3a629

[5] Inventable, COMO CONTROLAR UN RELÉ CON UN TRANSISTOR, Inventable. [En linea]: https://www.inventable.eu/controlar-rele-con-transistor/
