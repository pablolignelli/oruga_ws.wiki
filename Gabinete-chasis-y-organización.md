# Gabinete, chasis y organización

## Fijación de los sensores

### Problema

Los sensores BME680 y MPU-6050 estaban montados sobre una protoboard en una caja impresa en 3D, pegada al piso del chasis con cinta doble faz. Las conexiones de una protoboard no son robustas, con vibraciones o movimientos moderados tienden a aflojarse y esto lleva a interrumpir la comunicación I²C.

### Placa perforada

La solución fue trasladar ambos sensores a una placa perforada y soldar todas las conexiones. Los dos dispositivos comparten el bus I²C y la alimentación de 3,3 V, de modo que a la placa se conectan únicamente 4 pines.

Cabe destacar que el MPU-6050 y el BME680 requieren condiciones físicas distintas. La unidad inercial mide aceleraciones y velocidades angulares, por lo que debe quedar rígidamente unida al chasis para que sus medidas representen el movimiento del robot y no el de una caja que vibra. El sensor ambiental, en cambio, debe quedar expuesto al aire. Estos dos requisitos, que a primera vista parecen contradictorios, se resuelven con una caja fija al chasis y con aberturas.

### Caja de los sensores con ventilación

La placa se monta en una caja diseñada en FreeCAD [\[17\]](Referencias) e impresa en 3D. La figura siguiente muestra el diseño de la misma.

![Diseño de la caja de los sensores](imagenes/cad_caja_sensores.png)

*Figura. Diseño en 3D del Gabinete para la placa de sensores, con aberturas para el flujo de aire.*

![Sensores instalados en su caja](imagenes/caja_sensores_instalada.png)

*Figura. Placa de sensores instalada en su caja impresa en 3D.*

En el diseño se dejó una tolerancia de 0,5 mm entre las piezas, para que la tapa pueda calzar bien en la caja una vez impresas.

Con estos cambios, la placa de sensores queda fija al chasis sin partes sueltas, y las medidas de ambiente resultan menos afectadas por la propia caja.

## Gabinete del Odroid

El Odroid es la computadora que ejecuta ROS 2 y conecta al robot con la red.

Se adquirió un gabinete comercial ya armado, al que se le hizo un orificio usando un taladro para pasar el cable USB que lo une con el microcontrolador, y se fijó el Odroid en su interior mediante tornillos M3. De este modo la computadora queda protegida. 

![Robot con el gabinete instalado arriba](imagenes/gabinete-odroid.png)

*Figura. Gabinete del Odroid con la perforación para el cable USB.*

La fijación del gabinete al chasis queda fuera del alcance del proyecto y se deja como trabajo futuro (ver la sección siguiente).