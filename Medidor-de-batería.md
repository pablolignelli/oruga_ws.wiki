# Medidor de batería

## Requisitos y alternativas

El robot debe informar el estado de su batería para que se pueda decidir cuándo detenerse y recargarla, evitando tanto quedarse sin batería durante el uso como descargar la batería por debajo de su límite. Se evaluaron dos enfoques:

- **Circuito integrado *fuel gauge*.** Estos circuitos integrados dedicados estiman el estado de carga a partir del voltaje y, en algunos casos, de la corriente. Muchos de ellos están pensados para una o dos celdas [\[11\]](Referencias), por lo que no resultan aplicables directamente a una batería 3S, y no se encontró ningún modelo accesible que admitiera una batería de tres celdas.
- **Medición directa del voltaje con el ADC del ESP32.** Solo requiere un divisor resistivo y no agrega componentes activos. Ofrece menos información (únicamente el voltaje), aunque suficiente como indicador del nivel de carga.

Se optó por la segunda alternativa por su disponibilidad y simplicidad. Como contrapartida, el robot no mide la corriente consumida, de modo que no es posible estimar la carga consumida por integración (*coulomb counting*).

### Limitaciones de estimar la carga solo con el voltaje

Estimar el estado de carga solo a partir del voltaje tiene limitaciones conocidas. La curva de voltaje en función de la carga es muy plana en la zona central, por lo que el voltaje discrimina mal entre, por ejemplo, el cuarenta y el sesenta por ciento de carga, y mejor en los extremos, que es justamente donde resulta más útil para decidir cuándo recargar.

## Divisor de voltaje

Una batería 3S de litio opera entre aproximadamente 9 V (descargada) y 12,6 V (carga completa), con valor nominal de 11,1 V. El ADC del ESP32 solo admite voltajes menores al de alimentación del microcontrolador (3,3 V), por lo que es necesario atenuar la señal. Dado un divisor con resistencia superior $R_1$ e inferior $R_2$, el voltaje en el pin es

$$V_{\text{pin}} = V_{\text{bat}} \cdot \frac{R_2}{R_1 + R_2}, \qquad k = \frac{R_1+R_2}{R_2},$$

donde $k$ es la razón de división, que el firmware utiliza para reconstruir el voltaje de la batería a partir de la medida en el pin.

### Primera versión: divisor armado a mano

En una primera instancia se armó el divisor con dos resistencias, $R_1=47\ \text{k}\Omega$ y $R_2=10\ \text{k}\Omega$, para una razón $k=5{,}7$. Con la batería completamente cargada, el voltaje en el pin es de $12{,}6/5{,}7\approx 2{,}21\ \text{V}$ y la corriente que circula es de apenas $12{,}6\ \text{V}/57\ \text{k}\Omega\approx 0{,}22\ \text{mA}$, por lo que el consumo adicional es despreciable.

### Versión final: módulo divisor

Posteriormente se proporcionó un módulo divisor ya armado, con resistencias de 30 kΩ y 7,5 kΩ (razón $k=5$), que dejó el sistema funcionando sin necesidad de armar el circuito en el robot. Este es el componente que figura en el esquemático como `RN1` (ver [Adicionales](Adicionales#documentación-actualización-de-los-esquemáticos)).


### Cable de conexión

Para instalar el módulo fue necesario armar un cable que une un conector XT30 desde la batería con la bornera del divisor. El conector XT30 permite desconectar el módulo sin soldar sobre el cableado de potencia.

## Firmware

La lectura se implementó en la biblioteca `infrastructure` del firmware [\[8\]](Referencias), que agrupa las funciones propias de la infraestructura del robot (batería y parada de emergencia). Las decisiones principales son las siguientes:

- **Pin y unidad del ADC.** El ESP32 incluye dos unidades de conversión analógico-digital de doce bits: ADC1, accesible por los pines `GPIO32` a `GPIO39`, y ADC2 [\[12\]](Referencias), [\[13\]](Referencias). Se usa el `GPIO32`, perteneciente a la unidad ADC1. La unidad ADC2 es compartida con el controlador de WiFi y sus lecturas fallan mientras este está activo [\[13\]](Referencias); elegir ADC1 evita el problema si en el futuro se utiliza WiFi.
- **Atenuación y calibración.** Cada canal puede configurarse con distintas atenuaciones, que amplían el rango de entrada a costa de la exactitud; la mayor (12 dB) es la que permite medir voltajes cercanos al de alimentación, y es la que se usa, con resolución de 12 bits. Como el ADC del ESP32 no es lineal, se utiliza el esquema de calibración por ajuste de línea (*line fitting*) provisto por ESP-IDF [\[13\]](Referencias), que convierte la lectura cruda a milivoltios. Si la calibración no está disponible, se recurre a una estimación aproximada por proporción.
- **Promediado.** Cada medición es el promedio de dieciséis muestras crudas consecutivas, lo cual atenúa el ruido del ADC.
- **Período.** La tarea de medición se ejecuta una vez por segundo, ya que el voltaje de una batería varía lentamente.
- **Sin resistencias internas en el pin.** El pin del ADC no se configura como entrada digital con resistencia de *pull*, porque cargaría el divisor y desvirtuaría la medida.

El listado siguiente muestra el núcleo de la tarea de medición.

**Listado: Tarea de medición y publicación del voltaje de batería**

```cpp
static void battery_voltage_reader_task(void *arg) {
  TickType_t last_wake_time = xTaskGetTickCount();
  while (true) {
    int pin_mv = read_pin_mv(); // promedio de 16 muestras
    if (pin_mv >= 0) {
      /* sello de tiempo ... */
      msg_battery.voltage =
        pin_mv / 1000.0f * battery_divider_ratio;
      pr_publish_buf(publisher_battery, msg_battery,
        publisher_buf, sizeof(publisher_buf));
    }
    vTaskDelayUntil(&last_wake_time,
      pdMS_TO_TICKS(BATTERY_READER_PERIOD_MS));
  }
}
```

## Publicación en ROS 2

El voltaje se publica en el tópico `infrastructure/battery` con el tipo estándar `sensor_msgs/BatteryState` [\[14\]](Referencias), que incluye voltaje, corriente, carga, capacidad, porcentaje, estado, tecnología y datos por celda. Como referencia para el formato de la publicación se tomó el paquete `battery_state_broadcaster` de `ros2_controllers` [\[15\]](Referencias), que define cómo publicar estos datos desde un sistema de control. Como el robot mide únicamente el voltaje, el resto de los campos (corriente, carga, capacidad, porcentaje, temperatura) se informan con el valor `NaN`, tal como especifica la definición del mensaje [\[14\]](Referencias) para los datos no medidos. El campo `present` se informa como verdadero, y `frame_id` es `base_link`. La razón de división se pasa como parámetro en la inicialización del módulo, lo que permite cambiar el divisor sin modificar la biblioteca.