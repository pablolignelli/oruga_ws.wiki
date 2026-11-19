# Objetivo del proyecto

## Estado inicial y alcance

Al comenzar este trabajo el robot ya estaba armado y en funcionamiento: se desplazaba, publicaba su odometría y los datos de sus sensores, y podía comandarse mediante mensajes de ROS 2. Sin embargo, le faltaban elementos para poder utilizarlo en forma práctica y segura. El alcance planteado inicialmente fue el siguiente:

1. Agregar un medidor de batería.
2. Agregar un interruptor de emergencia para detener los motores.
3. Fijar el Odroid en un gabinete sobre el robot.
4. Ajustar todos los componentes al chasis, de modo que no quede nada suelto en el interior.
5. Agregar un cargador a la batería, para evitar tener que retirarla en cada carga.
6. Mejorar la organización interna del robot.

Durante el desarrollo se agregó una tarea no prevista: los esquemáticos del proyecto no incluían los sensores BME680 y MPU-6050, por lo que fue necesario actualizarlos, y con ellos las nuevas conexiones introducidas por el medidor de voltaje y el interruptor de emergencia.

## Objetivos

El objetivo general es dejar a Oruga en condiciones de ser utilizada como plataforma base de proyectos de robótica. Como objetivos específicos se plantean:

- Medir el voltaje de la batería y publicarlo en ROS 2 con un tipo de mensaje estándar.
- Permitir detener los motores en forma inmediata mediante un interruptor físico accesible, y publicar el estado de la parada de emergencia.
- Eliminar las conexiones frágiles del interior del robot y ubicar los sensores en un soporte fijo y adecuado para su medición.
- Alojar el Odroid en un gabinete con acceso al microcontrolador.
- Mantener actualizada la documentación eléctrica del robot.
