# Portafolio de Rosnnel Moncada

Este portafolio reúne mis diseños de procesadores RISC-V, sistemas en un chip, periféricos y redes neuronales en Verilog, así como sus aplicaciones en control digital y procesamiento de señales. En cada repositorio se incluyen la descripción del proyecto y los archivos que permiten reproducir las pruebas o consultar los resultados.

## [RoSCore V7.03](https://github.com/Rosnnel/RoSCore)

RoSCore es un procesador RISC-V parametrizable y configurable que permite explorar la arquitectura de computadores mediante la simulación y la implementación en FPGA de un núcleo de 32 bits. Es posible seleccionar una o dos vías de ejecución y habilitar de manera independiente las extensiones M, Zba y Zbb.

La posibilidad de conservar el conjunto de instrucciones y modificar la cantidad de vías permite comparar la ejecución de un mismo programa en dos configuraciones del procesador. Los [cinco bancos de prueba](https://github.com/Rosnnel/RoSCore/tree/main/tb) se ejecutan con `make test`. En la [historia de RoSCore](https://github.com/Rosnnel/RoSCore/blob/main/HISTORIA.md) se puede seguir su desarrollo, iniciado en agosto de 2025, a partir de las descripciones que conservo desde febrero de 2026.

## [RoSoC V7.03](https://github.com/Rosnnel/RoSoC)

RoSoC es un sistema de interconexión de unidades funcionales que permite conectar el procesador RoSCore con las memorias de instrucciones y de datos, los periféricos y las unidades de procesamiento de señales. El conjunto se implementa en una misma FPGA y permite estudiar la arquitectura de un sistema en un chip.

En los [33 bancos de prueba de RoSoC](https://github.com/Rosnnel/RoSoC/tree/main/tb) se comprueban tanto las unidades por separado como las transferencias que realiza el procesador al ejecutar un programa. Los bancos se ejecutan con `make test`. La [historia del sistema](https://github.com/Rosnnel/RoSoC/blob/main/HISTORIA.md) permite comparar la interconexión de las unidades funcionales en las veinte etapas documentadas.

## [ANN Modular](https://github.com/Rosnnel/ANN-Modular-Verilog)

ANN Modular es una arquitectura de red neuronal artificial en punto fijo descrita en Verilog. La red tiene cinco entradas, diez neuronas en la capa oculta y una neurona de salida. Al disponer de una descripción independiente de cada tipo de neurona se puede estudiar la distribución de los multiplicadores, los sumadores y los registros que conservan los resultados parciales.

El banco de pruebas compara 260 resultados con los obtenidos mediante una expresión matemática y permite comprobar que la salida se actualiza diez ciclos de reloj después de aceptar una muestra.

## Simulación y aplicaciones

[RoSoC IDE](https://github.com/Rosnnel/rosoc-ide) es un visor de señales digitales que permite recorrer las capturas obtenidas durante la ejecución de instrucciones y el funcionamiento de los módulos SPI, PWM y UART. Se incluyen también los resultados de 19 prácticas.

[RoSoC Acoustic DoA](https://github.com/Rosnnel/rosoc-acoustic-doa) es una aplicación que estima la dirección de llegada de una señal acústica mediante dos micrófonos. El cálculo tiene en cuenta la diferencia de tiempo que introduce la adquisición sucesiva de los dos canales.

[La comparación de los controladores IIR y ANN](https://github.com/Rosnnel/buck-iir-vs-ann) es un estudio experimental de la regulación de la tensión de salida de un convertidor reductor de corriente continua. Se presentan seis parejas de ensayos que permiten comparar el error de regulación ante cambios de la tensión de entrada y de la carga.

## Módulos en Verilog

[GenericPWM](https://github.com/Rosnnel/GenericPWM-Verilog) es un generador de señales moduladas por ancho de pulso que permite obtener varias salidas sincronizadas con una misma frecuencia y ajustar de manera independiente el ciclo de trabajo de cada una.

[Generic Master SPI](https://github.com/Rosnnel/SPI-Master-Verilog) es un controlador de comunicación serial que permite seleccionar la polaridad y la fase del reloj, el orden de los bits y la transmisión en modo *full duplex* o *half duplex*.

[SFIFO y AFIFO](https://github.com/Rosnnel/Generic-Synchronous-Asynchronous-FIFO-Memories) son dos memorias que permiten transferir datos en el orden en que fueron escritos. La primera se utiliza cuando los dos circuitos comparten el reloj y la segunda cuando funcionan con relojes independientes.

Estos tres módulos conservan la licencia CERN-OHL-S-2.0.

## Sistemas embebidos

[Pupi](https://github.com/Rosnnel/pupi-esp32) es una mascota electrónica de bolsillo desarrollada con el microcontrolador ESP32. El proyecto comprende el programa que determina su comportamiento, la interfaz gráfica, la prueba del modelo en el computador y el diseño de la carcasa para impresión en 3D.

Las siguientes condiciones se aplican al texto de este portafolio. Cada proyecto incluye su propia licencia.

Diseño y desarrollo de Rosnnel Moncada. La [licencia de estudio individual](LICENSE) permite estudiar y modificar el material en privado. La docencia institucional que requiera autorización se ofrece mediante licencia de pago. El uso comercial se acuerda por separado.
