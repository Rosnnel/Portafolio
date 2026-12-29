# Rosnnel Moncada · Diseño de sistemas digitales

Al desarrollar un sistema basado en un microprocesador se requiere establecer la relación entre las instrucciones que conforman un programa, la arquitectura que permite ejecutarlas y los circuitos mediante los cuales se adquiere o se entrega información a un dispositivo externo. Una de las ventajas de realizar la descripción de estos sistemas en Verilog es la posibilidad de observar en simulación cómo se ejecuta cada instrucción y posteriormente implementar el circuito en una FPGA.

Los proyectos que se presentan a continuación se han organizado de acuerdo con la función que cumplen dentro del sistema. Las descripciones del procesador y de los periféricos se pueden estudiar de manera independiente. En las aplicaciones se presentan algunas de las mediciones y pruebas realizadas a partir de estas implementaciones.

## RoSCore y RoSoC V7

En [RoSCore V7.03](https://github.com/Rosnnel/RoSCore) se describe el procesador RISC-V de cuatro etapas. Una misma configuración de instrucciones se puede implementar con una o dos vías de ejecución. Esto permite estudiar en qué condiciones se pueden emitir simultáneamente dos instrucciones y qué ocurre cuando una requiere el resultado de la anterior.

Al integrar el procesador con las memorias y los periféricos se obtiene [RoSoC V7.03](https://github.com/Rosnnel/RoSoC). En esta descripción se puede seguir, por ejemplo, la ejecución de una instrucción de almacenamiento hasta el instante en que se modifica el dato presente en las salidas de un puerto digital. Los dos repositorios comparten los mismos archivos del núcleo y los dieciséis perfiles de configuración.

| Repositorio | Prueba que se puede realizar |
|---|---|
| [RoSCore](https://github.com/Rosnnel/RoSCore/tree/v7.03) | Con `make test` se ejecutan cinco bancos para el procesador y sus unidades aritméticas. |
| [RoSoC](https://github.com/Rosnnel/RoSoC/tree/v7.03) | Con `make test` se ejecutan 33 bancos que incluyen memorias, buses, periféricos y pruebas de integración. |
| [RoSoC IDE](https://github.com/Rosnnel/rosoc-ide) | Al abrir el visor local se pueden recorrer las capturas de SPI, PWM, UART y ejecución de instrucciones. |

El desarrollo de RoSCore se inició en agosto de 2025. La primera copia conservada del procesador básico corresponde a febrero de 2026. La [evolución del núcleo](https://github.com/Rosnnel/RoSCore/blob/main/HISTORIA.md) y la [evolución del sistema](https://github.com/Rosnnel/RoSoC/blob/main/HISTORIA.md) permiten consultar veinte referencias, desde las primeras descripciones hasta la incorporación de M, Zba y Zbb en la versión configurable.

## Control digital y procesamiento de señales

En la [implementación modular de la red neuronal](https://github.com/Rosnnel/ANN-Modular-Verilog) se estudia la distribución de los productos y las sumas entre las etapas del circuito. Mediante una referencia matemática se comprueban 260 operaciones y se determina la latencia entre la captura de las entradas y la actualización de la salida.

La [comparación de los controladores IIR y ANN](https://github.com/Rosnnel/buck-iir-vs-ann) muestra el efecto que tiene la selección del intervalo de medida sobre el error de regulación de un convertidor buck. La [estimación de la dirección de llegada de una señal acústica](https://github.com/Rosnnel/rosoc-acoustic-doa) permite observar cómo se incorpora el desfase ocasionado por la adquisición sucesiva de dos canales de un conversor analógico digital.

## Módulos de hardware y sistemas embebidos

En el [generador PWM](https://github.com/Rosnnel/GenericPWM-Verilog) se establece la relación entre la resolución y la frecuencia que se puede obtener para un reloj determinado. El [maestro SPI](https://github.com/Rosnnel/SPI-Master-Verilog) permite seleccionar los flancos utilizados para desplazar y muestrear los datos. Las [memorias FIFO](https://github.com/Rosnnel/Generic-Synchronous-Asynchronous-FIFO-Memories) permiten comparar la transferencia de palabras entre dos circuitos que utilizan un reloj común o relojes independientes. Estos tres repositorios conservan la licencia CERN-OHL-S-2.0.

Finalmente, en [Pupi](https://github.com/Rosnnel/pupi-esp32) se presentan el programa desarrollado para el ESP32, la interfaz con el usuario y el diseño de la carcasa. La lógica de la aplicación se puede probar en el computador antes de realizar el montaje.

Las condiciones que se indican a continuación se aplican al texto de esta presentación. Cada proyecto incluye su propio archivo de licencia.

Diseño y desarrollo de Rosnnel Moncada. La [licencia de estudio individual](LICENSE) permite estudiar y modificar el material en privado. La docencia institucional que requiera autorización se ofrece mediante licencia de pago. El uso comercial se acuerda por separado.
