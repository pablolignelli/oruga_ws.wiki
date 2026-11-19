# La plataforma Oruga y su contexto

## Hardware

Oruga se basa en la plataforma comercial Lynxmotion A4WD3 [\[1\]](Referencias), un chasis con cuatro motores, que se agrupan en dos lados (izquierdo y derecho) accionados con orugas. El sistema de control es propio y se compone de los siguientes elementos principales, que se muestran en la figura siguiente y en el [esquemático](Adicionales#documentación-actualización-de-los-esquemáticos):

- **Microcontrolador ESP32** (módulo ESP32-PICO-KIT): lee los encoders, ejecuta el control de velocidad, atiende los sensores y publica la información hacia ROS 2. Va montado en el interior del robot.
- **Controlador de motores Sabertooth** [\[2\]](Referencias): recibe órdenes por puerto serie y entrega la potencia a los motores desde la batería.
- **Sensor ambiental BME680** [\[3\]](Referencias): mide temperatura, humedad, presión y resistencia de gas.
- **Unidad inercial MPU-6050** [\[4\]](Referencias): acelerómetro y giróscopo de tres ejes, con sensor de temperatura.
- **Batería LiPo de tres celdas en serie (3S)**: alimenta la potencia del robot, con un voltaje nominal de 11,1 V.
- **Odroid**: computadora que ejecuta ROS 2 y se conecta a internet. Va montada por fuera del robot.

![Robot Oruga](imagenes/oruga-viejo.jpg)

*Figura. Robot Oruga, plataforma sobre la que se realizó el trabajo. (Foto previa al trabajo del curso)*

## Software

El microcontrolador ejecuta un programa escrito en C++ sobre ESP-IDF y FreeRTOS, desarrollado con PlatformIO [\[5\]](Referencias). La comunicación con ROS 2 se realiza mediante Pico-ROS [\[6\]](Referencias), un cliente ROS 2 para microcontroladores que utiliza Zenoh-Pico [\[7\]](Referencias) como transporte. El código del firmware [\[8\]](Referencias) se organiza en bibliotecas independientes (movilidad, odometría, controlador de motores, sensores e infraestructura), cada una de las cuales declara sus propios publicadores y suscriptores.

En el Odroid se ejecuta un espacio de trabajo de ROS 2 [\[9\]](Referencias), [\[10\]](Referencias) que contiene el modelo URDF del robot, los archivos *launch* de ROS y un nodo de sincronización horaria. El espacio de trabajo se distribuye como una imagen de Docker que puede ejecutarse como servicio de `systemd`, junto con un enrutador Zenoh que actúa de puente entre el microcontrolador y la red de ROS 2.

---
Anterior: [Introducción](Introducción) · Siguiente: [Objetivo del proyecto](Objetivo-del-proyecto)
