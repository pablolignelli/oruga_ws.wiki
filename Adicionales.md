# Adicionales

## Documentación: actualización de los esquemáticos

El repositorio del firmware incluye los esquemáticos del robot, realizados con KiCad [\[18\]](Referencias). Al trabajar sobre la placa de sensores se constató que no incluían ni el BME680 ni el MPU-6050, por lo cual no reflejaban el estado real del robot. Se actualizaron incorporando:

- el **BME680** y el **MPU-6050**, conectados al bus I²C (faltaban incorporar antes del inicio del proyecto). 
- el **medidor de voltaje**: el módulo divisor `RN1` (30 kΩ/7,5 kΩ) entre la batería y el pin `GPIO32`, con la señal `ADC_BAT`.
- el **interruptor de emergencia**: el interruptor bipolar `SW2` (`SW_DPST`), con un polo en el camino de potencia hacia el Sabertooth y otro conectando 3V3 con el pin `GPIO4` (señal `ESTOP`).

La figura siguiente presenta el esquemático actualizado:

[![Esquemático actualizado del robot](imagenes/esquematico.png)](imagenes/esquematico.png)

*Figura. Esquemático actualizado del robot, con el medidor de voltaje (`RN1`, `ADC_BAT`), el interruptor de emergencia (`SW2`, `ESTOP`) y los sensores BME680 y MPU-6050.*

## Organización de los cables

Además, se dedicó un tiempo a dejar más prolijo el cableado interno del robot. A continuación se muestran los resultados:

### Antes 😢

![Cables poco facheros](imagenes/oruga-viejo.jpg)

### Después 🤪

![Cables re facheros](imagenes/cables-organizados.png)

