# Botón de emergencia

## Referencia de diseño

La norma ISO 13850 [\[16\]](Referencias) establece los principios de diseño de la función de parada de emergencia en maquinaria. Entre ellos, que la función esté siempre disponible y operativa, que su accionamiento tenga prioridad sobre cualquier otra función y que su liberación no reinicie por sí misma el funcionamiento. Aunque Oruga es un robot de investigación y no una máquina sujeta a esta norma, sus principios orientaron el diseño. En particular, resulta deseable que la parada no dependa del software, que puede fallar o bloquearse.

## Alternativas

Para detener los motores se consideraron dos opciones:

1. **Utilizar la entrada de parada de emergencia del Sabertooth.** El controlador dispone de un puerto dedicado que, al ser accionado, deshabilita la salida a los motores.
2. **Cortar toda la alimentación de la batería** mediante un interruptor en serie con el cableado de potencia.

Se eligió la segunda. Cortar la batería elimina la energía de los motores por una vía puramente eléctrica, independiente del software del microcontrolador, de la comunicación con ROS 2 y del propio controlador de motores, lo que se alinea con el principio de que la parada no debe depender de elementos que pueden fallar [\[16\]](Referencias).

La entrada de parada del Sabertooth tiene la ventaja de no interrumpir la alimentación de potencia, y por lo tanto no requiere que el interruptor soporte la corriente de los motores, en cambio, su efecto depende del propio controlador, que sigue siendo un componente electrónico que puede fallar, y la señal requiere un cableado que debe mantenerse en estado correcto. El corte de batería es más contundente y simple de razonar: sin energía, no hay movimiento.

## Diseño del circuito

Se utilizó un interruptor basculante bipolar de dos posiciones (*DPST*), cuyos dos polos se accionan simultáneamente. Un polo se utiliza para el camino de potencia, intercalado en el cable positivo que va de la batería al Sabertooth, y el otro para una señal lógica que se lee por GPIO. La figura siguiente muestra el circuito.

![Circuito del interruptor de emergencia](imagenes/circuito-boton-emergencia.png)

*Figura. Circuito del interruptor*



Cuando el interruptor está cerrado, el robot recibe potencia y el pin `ESTOP` ve 3,3 V; al abrirlo, se interrumpe la potencia y el pin queda en nivel bajo, gracias a la resistencia de *pull-down* que el firmware habilita en la entrada. El microcontrolador permanece alimentado y puede, por lo tanto, informar el estado de la parada incluso cuando los motores están sin energía.

## Instalación y diseño de la tapa

La instalación requirió dos trabajos. El primero fue soldar los extremos del cable de alimentación a los terminales de potencia del interruptor, después de seccionar el cable. El segundo fue fabricar una tapa que permitiera montar el interruptor en el chasis. La tapa se diseñó en dos dimensiones con FreeCAD [\[17\]](Referencias), un modelador paramétrico de código abierto, y se exportó en formato DXF, y luego se fabricó en acrílico con un plotter. La figura siguiente muestra el resultado.

![Interruptor montado en el chasis](imagenes/interruptor-montado.png)

*Figura. Interruptor de emergencia instalado en el chasis mediante la tapa diseñada.*

## Firmware

El firmware detecta el cambio de estado mediante una interrupción, evitando el polling continuo. La entrada se configura con *pull-down* y con interrupción por cualquier flanco. Una vez detectado un flanco, se espera durante 20 ms a que cesen los rebotes del contacto y luego se lee el nivel estable del pin. Si el estado resultante difiere del anterior, se invoca la función `trigger_emergency_stop`, que ejecuta una acción de *callback* registrada por la aplicación y publica el nuevo estado. En `main.cpp` el *callback* deshabilita los motores a través de `set_motor_enable`, de modo que, además del corte eléctrico, se detiene también el controlador de velocidad y se evita que, al liberar la parada, el robot arranque con una orden acumulada. El listado siguiente muestra la tarea de atención.

**Listado: Tarea de atención del interruptor de emergencia**

```cpp
static void emergency_stop_button_task(void *arg) {
  bool was_pressed = false;
  while (true) {
    ulTaskNotifyTake(pdTRUE, portMAX_DELAY);
    vTaskDelay(pdMS_TO_TICKS(DEBOUNCE_SETTLE_MS));
    bool pressed =
      gpio_get_level(emergency_stop_button) == 0;
    if (pressed != was_pressed)
      Infrastructure::trigger_emergency_stop(pressed);
    was_pressed = pressed;
  }
}
```

El estado se publica en el tópico `infrastructure/emergency_stop` como un mensaje `std_msgs/Bool`, con valor verdadero cuando la parada está activa. Solo se publica ante cambios de estado.