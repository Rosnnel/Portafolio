# Rosnnel Moncada · Diseño de sistemas digitales

Para encender un indicador cuando la temperatura de un recinto supera un límite establecido se requiere medir la temperatura, comparar el valor obtenido con el límite y modificar el estado de una salida. Al diseñar el sistema se debe establecer cómo se va a realizar cada una de estas operaciones y de qué manera se transfiere el resultado de una de ellas al circuito que realiza la siguiente.

La comparación se puede realizar mediante un circuito diseñado para tal fin o mediante una de las instrucciones de un programa. En los trabajos que se presentan a continuación se estudian ambas posibilidades. Para describir los circuitos se utiliza Verilog, un lenguaje que permite especificar el funcionamiento y la interconexión de los elementos de un sistema digital, simular su comportamiento y preparar su implementación en dispositivos de lógica programable (FPGA).

## Del programa al circuito que lo ejecuta

En un sistema programable, el procesador es el circuito encargado de leer, interpretar y ejecutar las instrucciones que conforman el programa. En [RoSCore V7.03](https://github.com/Rosnnel/RoSCore) se puede seguir, a partir de la suma de tres números, cómo se seleccionan los datos y en qué momento se dispone del resultado de cada operación. La posibilidad de configurar el procesador con una o dos vías de ejecución permite establecer en qué condiciones dos instrucciones se pueden ejecutar simultáneamente.

Para incorporar la lectura de una medida y la escritura en una salida se requieren, además del procesador, memorias y circuitos de entrada y salida denominados periféricos. Al implementar estos elementos en un mismo circuito integrado se obtiene un sistema en un chip (SoC). En [RoSoC V7.03](https://github.com/Rosnnel/RoSoC) se retoma el ejemplo de las tres muestras para observar cómo se presenta su suma en un puerto digital y cómo se puede utilizar el promedio para controlar un indicador.

Ambos repositorios comparten los mismos archivos del procesador y los dieciséis perfiles de configuración. La selección del banco de pruebas depende de la parte del sistema que se desea observar. En la tabla se distingue la simulación de los circuitos de la consulta de las señales obtenidas en simulaciones anteriores.

| Repositorio | Prueba que se puede realizar |
|---|---|
| [RoSCore](https://github.com/Rosnnel/RoSCore/tree/main/tb) | Con `make test` se ejecutan cinco bancos para el procesador y sus unidades aritméticas. |
| [RoSoC](https://github.com/Rosnnel/RoSoC/tree/main/tb) | Con `make test` se ejecutan 33 bancos que incluyen memorias, buses, periféricos y pruebas de integración. |
| [RoSoC IDE](https://github.com/Rosnnel/rosoc-ide) | Al abrir el visor local se pueden recorrer las capturas de SPI, PWM, UART y ejecución de instrucciones. |

El desarrollo de RoSCore se inició en agosto de 2025. La primera copia conservada del procesador básico corresponde a febrero de 2026. La [evolución del núcleo](https://github.com/Rosnnel/RoSCore/blob/main/HISTORIA.md) y la [evolución del sistema](https://github.com/Rosnnel/RoSoC/blob/main/HISTORIA.md) permiten consultar veinte referencias, desde las primeras descripciones hasta la incorporación de M, Zba y Zbb en la versión configurable.

## Control digital y procesamiento de señales

Cuando se desea mantener una variable próxima a una referencia es importante conocer también cómo ha cambiado su valor. En la [red neuronal artificial (ANN)](https://github.com/Rosnnel/ANN-Modular-Verilog) se utilizan cinco entradas que reúnen información del error y de las acciones aplicadas en instantes anteriores. Las neuronas de la primera capa realizan en paralelo los productos de estos datos por sus respectivos pesos. Mediante 260 casos de prueba se comprueban el resultado y los diez ciclos de reloj que transcurren desde la aceptación de una muestra hasta la actualización de la salida.

En la [comparación de dos controladores digitales](https://github.com/Rosnnel/buck-iir-vs-ann) se estudia la regulación de la tensión de salida de un convertidor reductor de corriente continua (*buck*). Al comparar el controlador basado en un filtro de respuesta infinita al impulso (IIR) con el basado en una red neuronal se puede observar cómo cambia el error absoluto medio al incluir o excluir la respuesta inicial del sistema.

El instante de adquisición de una medida también incide en la interpretación de los resultados. Al [estimar la dirección de llegada de una señal acústica](https://github.com/Rosnnel/rosoc-acoustic-doa) se estudia la diferencia de tiempo con que una onda llega a dos micrófonos y el desfase adicional que se introduce al tomar las muestras de los dos canales de manera sucesiva.

## Módulos de hardware y sistemas embebidos

Para modificar la fracción de un periodo durante la cual una salida permanece activa se utiliza la [modulación por ancho de pulso (PWM)](https://github.com/Rosnnel/GenericPWM-Verilog). En el generador se puede establecer la relación entre la resolución con la que se ajusta la duración del pulso y la frecuencia máxima que se puede obtener para un reloj determinado.

Al transmitir los bits de una palabra de manera sucesiva se debe indicar al receptor cuándo leer cada uno. En el [maestro de la interfaz serial SPI](https://github.com/Rosnnel/SPI-Master-Verilog) se pueden seleccionar los flancos de reloj utilizados para desplazar y muestrear los datos. Si el receptor requiere tiempo adicional para procesar cada palabra, las [memorias FIFO](https://github.com/Rosnnel/Generic-Synchronous-Asynchronous-FIFO-Memories) permiten conservar los datos pendientes en el orden en que se recibieron. Estos tres repositorios conservan la licencia CERN-OHL-S-2.0.

En [Pupi](https://github.com/Rosnnel/pupi-esp32) se presenta una mascota electrónica cuyo comportamiento depende de las acciones del usuario y del tiempo transcurrido entre ellas. Se incluyen el programa desarrollado para el microcontrolador ESP32, la prueba del comportamiento de la mascota en el computador y el diseño de las piezas que conforman la carcasa.

Las condiciones que se indican a continuación se aplican al texto de esta presentación. Cada proyecto incluye su propio archivo de licencia.

Diseño y desarrollo de Rosnnel Moncada. La [licencia de estudio individual](LICENSE) permite estudiar y modificar el material en privado. La docencia institucional que requiera autorización se ofrece mediante licencia de pago. El uso comercial se acuerda por separado.
