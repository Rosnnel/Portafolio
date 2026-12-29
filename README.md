# Rosnnel Moncada

**Arquitectura de computadores · FPGA · Control digital**

Diseño procesadores RISC-V, periféricos y aceleradores en Verilog. Me interesa comprobar qué sucede entre una instrucción y una señal física. Los proyectos de esta colección se pueden explorar desde un simulador, con un navegador o mediante los resultados de experimentos.

## Tres experimentos para empezar

| Proyecto | Pregunta de diseño | Cómo comprobarlo |
|---|---|---|
| [ANN modular](https://github.com/Rosnnel/ANN-Modular-Verilog) | ¿Cómo se comprueban diez neuronas ReLU que trabajan en paralelo? | Ejecuta `make test` para contrastar 260 transacciones con una referencia matemática. |
| [RoSCore](https://github.com/Rosnnel/RoSCore) | ¿Cómo se representa un bucle en RV32I? | Sigue seis instrucciones hasta que `x10` almacene 55. |
| [RoSoC](https://github.com/Rosnnel/RoSoC) | ¿Cómo distingue un periférico una lectura de una escritura? | Observa cómo el banco reúne ocho entradas y ocho salidas en la palabra `A53C`. |

## Del procesador a la aplicación

- **[RoSoC IDE](https://github.com/Rosnnel/rosoc-ide)** permite recorrer señales de SPI, PWM, UART y ensamblador en un visor local con cuatro ventanas de tiempo.
- **[Dirección de llegada](https://github.com/Rosnnel/rosoc-acoustic-doa)** muestra cómo el desfase de muestreo de dos micrófonos afecta la estimación del ángulo de una fuente sonora.
- **[IIR frente a ANN](https://github.com/Rosnnel/buck-iir-vs-ann)** compara seis pares de ensayos de regulación. El resultado depende de la ventana temporal utilizada para calcular el error.
- **[Pupi](https://github.com/Rosnnel/pupi-esp32)** reúne firmware en C++, una prueba de escritorio y el diseño de una carcasa para una mascota electrónica con ESP32.

## Biblioteca de hardware abierto

[Generador PWM](https://github.com/Rosnnel/GenericPWM-Verilog) · [Maestro SPI](https://github.com/Rosnnel/SPI-Master-Verilog) · [FIFO síncrona y asíncrona](https://github.com/Rosnnel/Generic-Synchronous-Asynchronous-FIFO-Memories)

Estos tres módulos están publicados bajo CERN-OHL-S-2.0. Cada repositorio incluye su propio texto y avisos.

## Trayectoria

| Periodo | Hito |
|---|---|
| Agosto de 2025 | Inicio de RoSCore. |
| Noviembre y diciembre de 2025 | Publicación de módulos de comunicaciones, temporización y memoria. |
| Febrero a abril de 2026 | Primer RV32I conservado, E/S mapeada en memoria e integración de RoSoC V1. |
| Segundo semestre de 2026 | Segmentación del procesador, control digital en FPGA y verificación de aplicaciones. |

## Uso de los materiales

La [licencia de esta presentación](LICENSE) se aplica al contenido propio del índice. Consulta la licencia de cada proyecto antes de reutilizarlo. En las ediciones de estudio individual, las autorizaciones para docencia institucional son de pago y los usos comerciales se acuerdan por separado. Puedes contactar mediante una incidencia del proyecto correspondiente, sin compartir información privada.
