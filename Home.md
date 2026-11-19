# Informe de proyecto: Integrar robot de exterior Oruga para robótica agropecuaria

**Autores:** Fabricio Correa (fabriciocorreac@protonmail.com), Pablo Lignelli (pablo.lignelli@fing.edu.uy)

**Tutor:** Jorge Visca (jvisca@fing.edu.uy)

Facultad de Ingeniería, Universidad de la República, Montevideo, Uruguay

## Resumen

Oruga es un robot diferencial sobre orugas, con un microcontrolador ESP32 que controla los motores y los sensores y una computadora Odroid que ejecuta ROS 2 y lo conecta con el resto de la red. Su objetivo es servir como una plataforma base para futuros proyectos de robótica, de modo que quienes los lleven a cabo no deban preocuparse por la plataforma de movilidad. Al inicio de este trabajo el robot ya funcionaba, pero carecía de elementos necesarios para su uso cotidiano. 


Este informe documenta las incorporaciones realizadas: 
- Medidor del voltaje de la batería basado en un divisor resistivo y el ADC del ESP32, cuya medición se publica en un tópico de ROS.

- Un interruptor de parada de emergencia que corta la alimentación de potencia a los motores y, a la vez, informa su estado por una señal lógica.

- La fijación robusta de los sensores BME680 y MPU-6050 sobre una placa perforada dentro de un gabinete impreso en 3D. 

- El diseño en FreeCAD de los componentes a imprimir en 3D: el gabinete para los sensores y la tapa para el interruptor de parada de emergencia. 

- La incorporación del Odroid en un gabinete comercial, la organización de los cables dentro del robot.

- La actualización de los esquemáticos en KiCad.

Se discuten las alternativas evaluadas, las decisiones de diseño y los aspectos que quedan como trabajo futuro.

![Robot Oruga](imagenes/oruga-1.png)

*Figura. Robot Oruga, plataforma sobre la que se realizó el trabajo.*

## Índice


1. [Plataforma Oruga](Plataforma-Oruga)
2. [Objetivo del proyecto](Objetivo-del-proyecto)
3. [Desarrollo](Desarrollo)
   - [Botón de emergencia](Botón-de-emergencia)
   - [Carga de batería](Carga-de-batería)
   - [Medidor de batería](Medidor-de-batería)
   - [Gabinete, chasis y organización](Gabinete-chasis-y-organización)
   - [Adicionales](Adicionales)
4. [Conclusiones](Conclusiones)

[Repositorios](Repositorios) · [Referencias](Referencias)
