<img src="https://www.fi.uba.ar/images/logo-fiuba.png" alt="logo-fiuba" width="300">
TA134 – Taller de Sistemas Embebidos

# Memoria del Trabajo Final: Juego de reflejos con pulsadores retroiluminados

Sistema embebido interactivo de estímulos visuales y pulsadores con gestión de dificultad y temporización no bloqueante.

## Autores

| Apellido, Nombre       | Padrón  |
| :--------------------- | :-----: |
| Santander, Cristian    | 112.109 |
| Flores Quiroga, Tobías | 111.546 |
| Itria, Franco          | 110.191 |

Docentes responsables: Dr. Ing. Ariel Lutenberg, Ing. Juan Manuel Cruz, Ing. Guillermo Andrés Musso Rodríguez

Fecha: 2026-12-11

Cuatrimestre de cursada: 2do cuatrimestre 2026  

---

## Resumen

En este trabajo se diseñó e implementó un juego electrónico autónomo de destreza y velocidad de reacción, inspirado en la mecánica del clásico *Whack-A-Mole*. Los elementos mecánicos tradicionales se reemplazaron por pulsadores retroiluminados distribuidos sobre un panel de juego, gestionados por un microcontrolador STM32 F103RB, y el puntaje se muestra en un display digital.

[queda por relevar: resumen de lo efectivamente logrado: módulos implementados, tipo de placa base utilizada, resultados principales de los ensayos (WCET, factor de uso, consumo) y estado final de cumplimiento de requisitos.]

---

## Registro de versiones

La tabla 0.1 resume el historial de revisiones y entregas de esta memoria.

| Revisión | Cambios realizados                                                  |    Fecha    |
| :------: | ------------------------------------------------------------------- | :---------: |
|   1.0    | Plantilla inicial de la memoria, elaborada a partir de la Propuesta | 2026-12-11  |
<p align="center"><em>Tabla 0.1: Registro de versiones del documento.</em></p>

---
# Índice general

- [Capítulo 1: Introducción general](#capítulo-1-introducción-general)
  - [1.1 Análisis de necesidad y objetivo](#11-análisis-de-necesidad-y-objetivo)
  - [1.2 Análisis de sistemas similares](#12-análisis-de-sistemas-similares)
  - [1.3 Selección del enfoque del trabajo](#13-selección-del-enfoque-del-trabajo)
  - [1.4 Diagrama en bloques general](#14-diagrama-en-bloques-general)
  - [1.5 Alcance del prototipo](#15-alcance-del-prototipo)
- [Capítulo 2: Introducción específica](#capítulo-2-introducción-específica)
  - [2.1 Requisitos](#21-requisitos)
  - [2.2 Casos de uso](#22-casos-de-uso)
  - [2.3 Descripción de módulos y tecnologías utilizadas](#23-descripción-de-módulos-y-tecnologías-utilizadas)
  - [2.4 Hardware y programación obligatorios y adicionales](#24-hardware-y-programación-obligatorios-y-adicionales)
- [Capítulo 3: Diseño e implementación](#capítulo-3-diseño-e-implementación)
  - [3.1 Arquitectura general](#31-arquitectura-general)
  - [3.2 Diseño de hardware](#32-diseño-de-hardware)
  - [3.3 Diseño de firmware](#33-diseño-de-firmware)
  - [3.4 Descripción del comportamiento](#34-descripción-del-comportamiento)
- [Capítulo 4: Bibliografía y referencias](#capítulo-4-bibliografía-y-referencias)

---

# Capítulo 1: Introducción general

En este capítulo se presenta el tema del trabajo, las alternativas de implementación consideradas, la selección del enfoque adoptado y el alcance previsto para el prototipo.

## 1.1 Análisis de necesidad y objetivo

Los juegos de reflejos tipo *Whack-A-Mole* se utilizan en entornos de entretenimiento y como herramienta didáctica para ejercitar la coordinación y la velocidad de reacción. Las implementaciones tradicionales dependen de piezas mecánicas móviles, que sufren desgaste y resultan difíciles de conseguir y mantener a nivel local.

El objetivo del trabajo fue desarrollar un juego electrónico autónomo de destreza y velocidad de reacción, en el que los elementos mecánicos tradicionales se reemplazan por un conjunto de pulsadores retroiluminados distribuidos sobre un panel de juego. Se buscó un prototipo funcional (MVP) en el que la dinámica se base en la activación aleatoria de los pulsadores mediante señales luminosas. El jugador debe identificar el estímulo y presionarlo en el menor tiempo posible para acumular puntos. La dificultad se gestiona a través de la velocidad de aparición de los estímulos y del tiempo máximo de respuesta.

Al finalizar el tiempo disponible para la partida, el dispositivo muestra automáticamente el puntaje total obtenido en un display digital. De esta manera se logra una integración completa entre hardware y *software* mediante una aplicación interactiva e intuitiva.

Los objetivos específicos del trabajo fueron los siguientes:

1. Diseñar un panel de juego con pulsadores retroiluminados controlados por un microcontrolador STM32 F103RB.
2. Implementar el *firmware* bajo una arquitectura *bare metal* de tipo *Event-Triggered System*, con código no bloqueante.
3. Mostrar el estado de la partida y el puntaje acumulado en un display digital.
4. Documentar y validar el funcionamiento mediante ensayos de hardware, de *firmware* y de integración.

## 1.2 Análisis de sistemas similares

Existen múltiples máquinas tipo arcade y juguetes domésticos orientados a la velocidad de reacción. La tabla 1.2.1 resume los sistemas relevados.

| Sistema                                                                                                                      | Descripción                                                                   | Limitaciones                                                            | Referencia  |
| ---------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------- |
| Máquina *Whac-A-Mole* comercial de gran formato                                                                              | Experiencia robusta, con elementos mecánicos que deben golpearse físicamente. | Costosa, pesada y cerrada a modificaciones o reprogramación.            | [1]         |
| Aplicación móvil para Android                                                                                                | Simula la mecánica en una pantalla táctil.                                    | Carece del estímulo físico e inmersivo de un botón real retroiluminado. | [2]         |
| Aplicación móvil para iOS                                                                                                    | Simula la mecánica en una pantalla táctil.                                    | Carece del estímulo físico e inmersivo de un botón real retroiluminado. | [3]         |
<p align="center"><em>Tabla 1.2.1: Sistemas similares disponibles y sus características principales.</em></p>
Las máquinas comerciales ofrecen una experiencia robusta, pero su costo, su tamaño y su carácter cerrado las alejan de un uso didáctico o de escritorio. Las aplicaciones móviles, por su parte, resuelven la lógica del juego pero no el estímulo físico. El presente trabajo se posiciona como una solución intermedia: un prototipo físico tangible, de funcionamiento intuitivo, que integra lógica programable y periféricos electrónicos, apto para demostrar la integración de hardware y *software* en un dispositivo autónomo de escritorio.

Se consideraron tres alternativas de implementación para cumplir los objetivos del juego de reflejos:

1. Juego de reflejos mecánico tradicional, basado en motores que elevan objetos que deben ser golpeados físicamente.
2. Juego electrónico básico sin display, con LEDs y pulsadores simples. El fin del juego se indicaría con un mecanismo básico, como un modo de iluminación de los mismos LEDs o un *buzzer* que emita sonido.
3. Juego con pulsadores retroiluminados y display digital, con una unidad de control que maneja la lógica de los actuadores (botones arcade con iluminación integrada para los estímulos) y un display para mostrar el puntaje en tiempo real.

Para comparar estas alternativas, se tienen en cuenta cinco aspectos característicos, ponderados del 1 al 10:

1. **Disponibilidad del hardware (9):** Facilidad para conseguir componentes en el mercado (microcontroladores, botones arcade, displays) frente a piezas mecánicas específicas.
2. **Calidad de la experiencia de juego (10):** El nivel de *feedback* visual y la claridad del objetivo y puntaje para el jugador.
3. **Escalabilidad del sistema (7):** Capacidad de futuras ampliaciones (multijugador, récords, conectividad).
4. **Dificultad técnica / Tiempo de implementación (8):** Balance entre el desafío de programación e integración electrónica y el tiempo disponible.
5. **Costo (6):** Presupuesto necesario para botones especiales, pantallas y fuentes de alimentación.

La Tabla 1.2.2 muestra los valores ponderados asignados a cada alternativa.

<table>
    <thead>
        <tr>
            <th rowspan="2">Criterio</th>
            <th colspan="2">Mecánico tradicional</th>
            <th colspan="2">Electrónico básico (sin display)</th>
            <th colspan="2">Retroiluminado y con display (Propuesto)</th>
        </tr>
        <tr>
            <th>Puntaje</th>
            <th>Puntaje Ponderado</th>
            <th>Puntaje</th>
            <th>Puntaje Ponderado</th>
            <th>Puntaje</th>
            <th>Puntaje Ponderado</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td align="center">Disponibilidad de Hardware <br>(peso: 9)</td>
            <td align="center">4</td>
            <td align="center">36</td>
            <td align="center">10</td>
            <td align="center">90</td>
            <td align="center">9</td>
            <td align="center">81</td>
        </tr>
        <tr>
            <td align="center">Calidad de la experiencia <br>(peso: 10)</td>
            <td align="center">9</td>
            <td align="center">90</td>
            <td align="center">5</td>
            <td align="center">50</td>
            <td align="center">10</td>
            <td align="center">100</td>
        </tr>
        <tr>
            <td align="center">Escalabilidad del sistema <br>(peso: 7)</td>
            <td align="center">3</td>
            <td align="center">21</td>
            <td align="center">6</td>
            <td align="center">42</td>
            <td align="center">9</td>
            <td align="center">63</td>
        </tr>
        <tr>
            <td align="center">Dificultad técnica / Tiempo <br>(peso: 8)</td>
            <td align="center">3</td>
            <td align="center">24</td>
            <td align="center">9</td>
            <td align="center">72</td>
            <td align="center">8</td>
            <td align="center">64</td>
        </tr>
        <tr>
            <td align="center">Costo <br>(peso: 6)</td>
            <td align="center">4</td>
            <td align="center">24</td>
            <td align="center">9</td>
            <td align="center">54</td>
            <td align="center">7</td>
            <td align="center">42</td>
        </tr>
        <tr>
            <td align="center"><strong>Puntaje Total</strong></td>
            <td align="center">-</td>
            <td align="center">195</td>
            <td align="center">-</td>
            <td align="center">308</td>
            <td align="center">-</td>
            <td align="center"><strong>350</strong></td>
        </tr>
    </tbody>
</table>
<p align="center"><em>Tabla 1.2.2: Comparación de alternativas de proyecto.</em></p>

## 1.3 Selección del enfoque del trabajo

Considerando la Tabla 1.2.2, se decide avanzar con la implementación del **Juego con pulsadores retroiluminados y display digital**. La variante mecánica tradicional presenta graves problemas de disponibilidad de hardware a nivel local y tiempos de implementación excesivos debido al desgaste de partes móviles. Por otro lado, la versión electrónica básica limita severamente la experiencia de usuario al no brindar métricas claras del desempeño.

El proyecto seleccionado ofrece el balance perfecto: utiliza componentes electrónicos estándar fácilmente asequibles (sobre todo considerando que se comprarán vía sitios nacionales para minimizar tiempos de envío), proporciona una interfaz visual más cómoda para el usuario a través del display y los botones retroiluminados, y establece una arquitectura controlada por una unidad central que escala fácilmente hacia futuras etapas (como conectividad, modos multijugador o almacenamiento de récords, los cuales quedan fuera del alcance inicial).

## 1.4 Diagrama en bloques general

El sistema está centralizado en un microcontrolador **STM32 F103RB**, el cual actúa como la unidad de procesamiento encargada de gestionar la lógica del juego, leer las entradas de la interfaz de usuario, controlar los periféricos de salida y administrar los módulos de conectividad. En el diagrama de la Figura 1.4 se clasifican los periféricos según su protocolo de comunicación y se indica el alcance inicial del proyecto diferenciando los módulos del MVP (líneas continuas) de las ampliaciones futuras (líneas punteadas), a implementar en caso de disponer del tiempo necesario.

<p align="center">
	<img src="/img/diagrama_de_bloques.png" alt="Diagrama de bloques del sistema" width="600">
</p>
<p align="center"><em>Figura 1.4.1: Diagrama en bloques general del sistema. Las líneas continuas indican los módulos del MVP y las punteadas las ampliaciones previstas.</em></p>

**Componentes del MVP:**
* **Botón de inicio:** Interfaz de entrada digital conectada a un pin **GPIO** del microcontrolador, encargada de inicializar la partida.
* **Botones 1 al 8:** Entradas digitales que conforman el panel de juego principal. Se conectan a través de pines **GPIO** para registrar la velocidad y precisión de las respuestas del jugador.
* **LEDs 1 al 8:** Representan la retroiluminación de los botones de juego. Operan como salidas digitales controladas vía **GPIO** para indicar visualmente qué pulsador debe ser presionado.
* **LED indicador de inicio:** Asociado al botón de inicio, se enciende para indicar que hay una partida en curso. Se conecta como parte del mismo arreglo de LEDs.
* **Display:** Pantalla de salida que muestra el estado de la partida y el puntaje acumulado, conectada al microcontrolador mediante el bus de datos **I2C**.

**Componentes de escalabilidad:**
* **Sensor LDR:** Fotorresistencia de entrada conectada a un pin **ADC** (Conversor Analógico-Digital). Permitirá sensar la luz ambiente para ajustar dinámicamente el contraste o brillo del display.
* **Buzzer:** Actuador de salida sonoro controlado mediante una señal **PWM** (Modulación por Ancho de Pulsos) para proporcionar efectos de sonido inmersivos (aciertos, errores y fin del tiempo).
* **Memoria E2PROM:** Módulo de conectividad no volátil destinado al almacenamiento permanente de los mejores puntajes, gestionado mediante los buses de comunicación **I2C o SPI**.
* **Módulo BLE (Bluetooth Low Energy):** Periférico de conectividad inalámbrica enlazado a través de comunicación serie **UART** para futuras integraciones, como el envío de estadísticas a una aplicación móvil.
* **Enlace multijugador:** Interfaz de comunicación operada mediante un puerto **UART** que permitirá la interconexión directa con otra consola idéntica para habilitar modos de juego competitivos simultáneos.

## 1.5 Alcance del prototipo

El alcance previsto para el MVP comprende la activación aleatoria de pulsadores retroiluminados, el registro de aciertos y errores, la gestión de la dificultad, la finalización automática de la partida por tiempo y la visualización del puntaje en un display digital. Los modos multijugador, el almacenamiento de récords y la conectividad inalámbrica quedaron fuera del alcance inicial y se contemplaron como ampliaciones, a implementar en caso de disponer del tiempo necesario.

---

# Capítulo 2: Introducción específica

En este capítulo se presentan los requisitos del sistema, los casos de uso y la descripción de los módulos y tecnologías utilizados que no fueron diseñados en el trabajo.

## 2.1 Requisitos

En la tabla 2.1 se detallan los requisitos funcionales definidos al inicio del trabajo para el alcance del MVP, tomados de la Propuesta.

| Grupo               | ID  | Descripción                                                                                                                                      |
| ------------------- | :-: | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Lógica y control    | 1.1 | El sistema contará con una unidad de control que seleccionará de forma aleatoria qué pulsador debe activarse.                                    |
|                     | 1.2 | El sistema gestionará la velocidad de aparición de los estímulos y el tiempo máximo de respuesta para determinar la dificultad.                  |
|                     | 1.3 | El inicio y la finalización de las partidas se realizarán de forma automática en base a un tiempo de juego preestablecido.                       |
| Interfaz de usuario | 2.1 | El panel de juego estará compuesto por pulsadores físicos que incluirán indicadores luminosos para identificar el estímulo activo.               |
|                     | 2.2 | El sistema contará con un pulsador de inicio dedicado exclusivamente para habilitar una nueva secuencia de juego.                                |
|                     | 2.3 | Se incorporará un display digital que mostrará el puntaje acumulado durante la partida y el resultado al finalizar.                              |
| Puntuación y reglas | 3.1 | Si el jugador presiona el pulsador iluminado en el tiempo establecido, el sistema registrará una respuesta correcta y sumará un punto.           |
|                     | 3.2 | Si el jugador presiona un pulsador apagado, el sistema registrará una respuesta incorrecta (no suma puntos, con posible penalización).           |
|                     | 3.3 | Si se agota el intervalo del estímulo sin respuesta, la oportunidad se pierde y el sistema genera una nueva secuencia luminosa.                  |
| Energía             | 4.1 | El sistema de alimentación proporcionará las tensiones necesarias y estables para la unidad de control, los LEDs de los pulsadores y el display. |
| Escalabilidad       | 5.1 | Memoria externa (EEPROM): El sistema almacenará los mejores puntajes históricos incluso al apagarse.                                             |
|                     | 5.2 | Módulo de Audio (Buzzer): El sistema emitirá sonidos de acierto, error y fin de partida.                                                         |
|                     | 5.3 | Sensor LDR: El brillo de los pulsadores y el display se ajustará automáticamente según la luz ambiente.                                          |
|                     | 5.4 | Módulo BLE/Wi-Fi: Permitirá enviar los puntajes a una aplicación móvil.                                                                          |
|                     | 5.5 | Enlace multijugador: Permitirá conectar dos consolas para partidas competitivas simultáneas.                                                     |
<p align="center"><em>Tabla 2.1: Requisitos funcionales del MVP.</em></p>

## 2.2 Casos de uso

En las Tablas 2.2.2 a 2.2.4 se presentan 3 casos de uso para el sistema.

##### **2.2.1 Caso de uso 1: El usuario inicia y juega una partida**

| Elemento            | Definición                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Disparador          | El jugador presiona el "pulsador de inicio" para comenzar a jugar.                                                                                                                                                                                                                                                                                                                                                                                           |
| Precondiciones      | El sistema está encendido y alimentado. No hay ninguna partida en curso. El marcador en el display digital se encuentra en cero o mostrando el puntaje anterior.                                                                                                                                                                                                                                                                                             |
| Flujo principal     | El jugador presiona el botón de inicio. La unidad de control reinicia el display digital a "0" y arranca el temporizador de la partida. El sistema selecciona un pulsador aleatorio y enciende su retroiluminación. El jugador identifica la luz y lo presiona rápidamente. El sistema detecta la pulsación, apaga la luz, suma un punto en el display y repite el ciclo generando un nuevo estímulo aleatorio hasta que se agote el tiempo total del juego. |
| Flujos alternativos | a) El jugador presiona el botón de inicio mientras una partida ya está en curso: El sistema ignora el comando para evitar reinicios accidentales.                                                                                                                                                                                                                                                                                                            |
<p align="center"><em>Tabla 2.2: Primer caso de uso.</em></p>
<p align="center">
	<img src="/img/caso_1.png" alt="Caso de uso 1" width="600">
</p>
<p align="center"><em>Figura 2.2: Diagrama de secuencias del primer caso de uso.</em></p>

##### **2.2.2 Caso de uso 2: El jugador comete un error (Respuesta incorrecta u Omisión)**

| Elemento            | Definición                                                                                                                                                                                                                                                                                                       |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Disparador          | El jugador (a) presiona un botón equivocado o (b) no llega a presionar el botón a tiempo.                                                                                                                                                                                                                        |
| Precondiciones      | Una partida se encuentra en curso. Un pulsador específico está actualmente iluminado esperando interacción.                                                                                                                                                                                                      |
| Flujo principal     | El jugador presiona un pulsador que no es el que se encuentra iluminado. El sistema detecta la lectura inválida, registra el error, no suma ningún punto al marcador (y aplica penalización interna si está configurada), apaga el estímulo actual y genera inmediatamente uno nuevo para continuar la dinámica. |
| Flujos alternativos | a) Tiempo agotado: El jugador no presiona ningún botón y el tiempo asignado al estímulo expira. El sistema apaga el botón iluminado, considera la oportunidad perdida (sin sumar puntos) y enciende uno nuevo.                                                                                                   |
<p align="center"><em>Tabla 2.2.2: Segundo caso de uso.</em></p>
<p align="center">
	<img src="/img/caso_2.png" alt="Caso de uso 2" width="600">
</p>
<p align="center"><em>Figura 2.2.2: Diagrama de secuencias del segundo caso de uso.</em></p>

##### **2.2.3 Caso de uso 3: Finalización automática de la partida**

| Elemento            | Definición                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Disparador          | El temporizador global de la partida llega a su fin.                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Precondiciones      | El jugador está en medio de una partida, respondiendo a los estímulos.                                                                                                                                                                                                                                                                                                                                                                                                            |
| Flujo principal     | El tiempo total establecido para la partida se agota. La unidad de control detiene inmediatamente la generación de nuevos estímulos aleatorios y apaga cualquier pulsador que se encuentre iluminado. El sistema bloquea el registro de nuevas pulsaciones y el display digital parpadea o mantiene fijo el puntaje final acumulado para que el jugador pueda visualizar su desempeño. El sistema queda en estado de espera hasta que se vuelva a accionar el pulsador de inicio. |
| Flujos alternativos | a) El jugador presiona un botón milisegundos después de que termine el tiempo: La unidad de control descarta la entrada ya que el estado del juego pasó a "finalizado".                                                                                                                                                                                                                                                                                                           |
<p align="center"><em>Tabla 2.2.3: Tercer caso de uso.</em></p>
<p align="center">
	<img src="/img/caso_3.png" alt="Caso de uso 3" width="600">
</p>
<p align="center"><em>Figura 2.2.3: Diagrama de secuencias del tercer caso de uso.</em></p>

## 2.3 Descripción de módulos y tecnologías utilizadas

En esta sección se describen los módulos de hardware y las herramientas de terceros utilizados en el trabajo, que no fueron diseñados ni implementados por los autores. Para cada módulo se indica el modelo empleado, su función y el criterio de elección.

### 2.3.1 Placa NUCLEO-F103RB

La unidad de procesamiento central del sistema es la placa de desarrollo **STM32 NUCLEO-F103RB**, basada en el microcontrolador **STM32F103RBT6** con núcleo **ARM Cortex-M3** de 32 bits (frecuencia de reloj de hasta 72 MHz, 128 KB de memoria Flash y 20 KB de SRAM) [5], [6], [7]. Incluye un depurador/programador **ST-LINK/V2-1** integrado por USB y conectores compatibles con el formato _Arduino Uno V3_ y _ST morpho_, lo que simplifica la conexión de periféricos y la depuración en tiempo real mediante _Live Expressions_.

En el proyecto se utilizan los siguientes periféricos internos del microcontrolador:
- **GPIO:** 12 pines dedicados al control independiente de las matrices 3×3 (6 salidas para filas y columnas de la matriz de LEDs; 3 salidas y 3 entradas con _Pull-Up_ interno para la matriz de pulsadores).
- **SysTick:** generador de la base de tiempos con interrupción periódica cada 1 ms para el planificador no bloqueante y los temporizadores del juego.
- **I²C:** bus serie para la comunicación con el display LCD.
- **ADC:** adquisición de la señal analógica del sensor LDR.

El criterio de elección responde tanto a su adopción como plataforma estándar de la cátedra como a su disponibilidad de periféricos, pines tolerantes a 5 V y margen de memoria Flash/SRAM para alojar el firmware modular sin compromisos de rendimiento.

<p align="center">
	<img src="/img/F103RB.jpg" alt="Placa NUCLEO-F103RB" width="600">
</p>

### 2.3.2 Pulsadores retroiluminados

El sistema emplea un total de **9 pulsadores con LED integrado** (8 destinados a los estímulos aleatorios del juego, `ID 0` a `ID 7`, y 1 dedicado al inicio/detención de la partida e indicación visual de estado activo, `ID 8`). Para optimizar el uso de pines del microcontrolador y desacoplar el sensado de la actuación, los contactos de los pulsadores y los diodos LED se conectan en dos **matrices 3×3 independientes**:

- **Matriz de LEDs (3×3):** ánodos agrupados por filas (`D2, D4, D5`, con resistencias limitadoras en serie) y cátodos por columnas (`D7, D8, D10`), excitados mediante multiplexación por persistencia de visión.
- **Matriz de pulsadores (3×3):** filas como salidas (`A0, A1, A2`) y columnas como entradas con resistencia _Pull-Up_ interna (`D11, D12, D13`), escaneadas mediante el algoritmo de "Cero Móvil" (_Walking Zero_).

El criterio de elección de pulsadores retroiluminados responde a la ergonomía propia de un juego de reflejos: unificar el estímulo visual y el punto de contacto físico reduce la latencia de respuesta del usuario y mejora la claridad de la interfaz.

[Por el momento se realizaron pruebas con pulsadores SPST normalmente abiertos genéricos y LEDs de 5mm sobre un protoboard. De cara a la implementación final se utilizarán botones de arcade retroiluminados.]

### 2.3.3 Display

Se utiliza un display alfanumérico **LCD 1602A** (tecnología STN/LCD de 16 columnas × 2 filas, basado en controlador compatible con HD44780) acoplado a un **módulo expansor I²C basado en el integrado PCF8574** [8]. El conjunto se alimenta con **5 V** y se vincula a la placa NUCLEO-F103RB mediante únicamente dos líneas de señal (`SDA` y `SCL`), reduciendo drásticamente la cantidad de pines GPIO requeridos frente a una interfaz paralela de 4 u 8 bits —aspecto clave dado que las dos matrices 3×3 ya ocupan 12 pines digitales—.

El display se emplea para presentar el puntaje acumulado (`g_game_score`), el tiempo restante de partida (`g_game_time_ms`), el estado del sistema y los menús interactivos de configuración (selección de dificultad y duración de partida).

[Pines aún no asignados.]

<p align="center">
	<img src="/img/display.jpg" alt="display" width="600">
</p>

<p align="center">
	<img src="/img/i2c.jpg" alt="i2c" width="600">
</p>

### 2.3.4 Sensor LDR

Se incorpora un módulo sensor de luz ambiente de la línea **MH Sensor Series** con fotorresistencia (**LDR**). Este módulo integra la LDR dentro de un divisor resistivo junto con un comparador **LM393** y un potenciómetro de ajuste de umbral, disponiendo de alimentación de 3,3 V a 5 V, una salida digital (`DO`) y una salida analógica (`AO`).

Para obtener una medición continua del nivel de iluminación ambiente se utiliza la salida analógica (`AO`) conectada a un canal ADC del STM32F103RB, con el objetivo de ajustar automáticamente el brillo/contraste del display o habilitar funciones dependientes de la luz ambiente. Su elección se debe a su bajo costo, facilidad de integración directa con el ADC sin requerir circuito divisor externo y disponibilidad comercial.

[Queda por asignar pin ADC para integrar el módulo.]

<p align="center">
	<img src="/img/ldr.jpg" alt="ldr" width="600">
</p>

### 2.3.5 Buzzer

Para la retroalimentación sonora del usuario se dispone de un **módulo buzzer pasivo** compatible con Arduino, orientado a señalizar eventos del juego tales como aciertos, errores, inicio y finalización de partida. Al tratarse de un buzzer pasivo, su excitación requiere una señal oscilante —generada mediante **PWM** desde un temporizador (_Timer_) del microcontrolador—, lo que permitirá emitir distintos tonos según el evento sin introducir retardos bloqueantes. Actualmente se cuenta con el módulo físico, encontrándose pendientes el modelado de la interfaz eléctrica, la asignación del canal de salida y su integración en el firmware.

[Queda por asignar pin ADC para integrar el módulo.]

<p align="center">
	<img src="/img/buzzer.jpg" alt="buzzer" width="600">
</p>

### 2.3.6 Fuente de alimentación

En la etapa de desarrollo y depuración el sistema se alimenta a **5 V** a través del puerto **USB** conectado a una computadora portátil (mediante el conector Mini-USB del ST-LINK integrado en la NUCLEO-F103RB). Para la operación autónoma del prototipo resulta suficiente un **cargador USB genérico de teléfono celular (5 V)**, que provee una corriente nominal ampliamente superior a la requerida por el sistema (típicamente 1 A a 2 A).
A partir de esta entrada de 5 V, la placa NUCLEO-F103RB dispone de reguladores lineales internos que generan el riel de **3,3 V** para alimentar al microcontrolador y los periféricos de lógica de 3,3 V, manteniendo disponible la línea de **5 V** para módulos como el display LCD 1602A.

## 2.4 Hardware y programación obligatorios y adicionales

En las Tablas 2.6 y 2.7 se detalla cómo se abordó en el trabajo cada elemento de hardware y de programación solicitado por la cátedra, así como los elementos adicionales incorporados.

| **Elemento**                                   | **Tipo**    | **Implementación en el trabajo**                                                                                                                                                          |
| ---------------------------------------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pulsadores (_buttons_)                         | Obligatorio | Matriz 3×3 de 9 pulsadores (8 de juego `ID 0–7` y 1 de inicio/detención `ID 8`) leídos en `A0, A1, A2` (filas) y `D11, D12, D13` (columnas con _Pull-Up_) mediante barrido "Cero Móvil".  |
| LEDs                                           | Obligatorio | Matriz 3×3 de 9 LEDs (8 de estímulo `ID 0–7` y 1 indicador de partida activa `ID 8`) en `D2, D4, D5` (filas/ánodos) y `D7, D8, D10` (columnas/cátodos), manejados por multiplexación POV. |
| _Buzzer_                                       | Obligatorio | [COMPLETAR: modelo y función asignada (señalización sonora de acierto/error/fin de partida)]                                                                                              |
| Sensores analógicos                            | Obligatorio | Módulo sensor LDR (_MH Sensor Series_) conectado por salida analógica (`AO`) a un canal ADC del STM32 para censado de luz ambiente.                                                       |
| Placa base                                     | Obligatorio | Se pretende utilizar un circuito impreso, diseñado en Kicad EDA.                                                                                                                          |
| Display digital (I2C)                          | Adicional   | Display LCD alfanumérico **1602A** (16×2) con módulo expansor **I²C PCF8574** para visualización de puntaje, tiempo restante y menú.                                                      |
| Matrices 3×3 multiplexadas (LEDs + pulsadores) | Adicional   | Optimización de pines GPIO (12 pines para 18 elementos entre LEDs y pulsadores) con barrido hardware desacoplado de la lógica de juego.                                                   |
<p align="center"><em>Tabla 2.6: Hardware obligatorio y adicional del trabajo.</em></p>

| **Elemento**                                                                     | **Tipo**    | **Implementación en el trabajo**                                                                                                                                                                                                                 |
| -------------------------------------------------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| _Bare metal_ (sin sistema operativo), _Event-Triggered System_                   | Obligatorio | Firmware desarrollado sobre arquitectura _Bare Metal ETS_ basada en la plantilla de la cátedra (`app.c` y módulos `task_*`), sin RTOS.                                                                                                           |
| Estructura modular (escrutar, procesar, actuar)                                  | Obligatorio | Separación estricta de responsabilidades: `task_sensor` (escrutinio de matriz y antirrebote), `task_system` (lógica del juego y tiempos), `task_actuator` (multiplexación LED) y `task_display` (interfaz visual).                               |
| Ejecutor cíclico _super-loop_ con una vuelta menor a 1 ms                        | Obligatorio | Bucle principal en `app_update()` ejecutado periódicamente cada _tick_ de 1 ms.                                                                                                                                                                  |
| _Tick_ de 1 ms (SysTick y _callback_)                                            | Obligatorio | Interrupción periódica de SysTick cada 1 ms (`HAL_SYSTICK_Callback`) utilizada como base de tiempos _Soft RTC_ para todas las tareas y contadores del juego.                                                                                     |
| Tareas no bloqueantes, temporizadas o no                                         | Obligatorio | Todas las esperas (antirrebote de 50 ms, tiempo máximo de respuesta, pausa entre estímulos y duración de partida de 30 s) se gestionan mediante contadores por software sin `HAL_Delay()`.                                                       |
| Diagramas de estado con interfaces (colas, estructuras, arreglos de estructuras) | Obligatorio | FSMs implementadas con arreglos de datos (`task_sensor_dta_list[9]`, `task_actuator_dta_list[9]`, `task_system_dta_list`) e intercambio desacoplado mediante colas de eventos (`put_event_task_system`, `put_event_task_actuator`).              |
| Al menos dos modos de operación                                                  | Obligatorio | Despachador `g_task_system_mode` en `task_system_update()` con modo `NORMAL` implementado (`ST_SYS_IDLE`, `ST_SYS_PLAYING`, `ST_SYS_PLAYING_PAUSE`) y arquitectura preparada para incorporar el modo `SETUP`. ]                                  |
| Periféricos por I2C y/o SPI                                                      | Obligatorio | Control del display LCD 1602A mediante interfaz I²C (expansor PCF8574)                                                                                                                                                                           |
| Periféricos gestionados por _polling_, interrupciones o DMA                      | Obligatorio | SysTick gestionado por interrupción; barrido matricial GPIO por _polling_ periódico no bloqueante (1 ms).                                                                                                                                        |
| Multiplexación POV, barrido "Cero Móvil" y secuencia pseudoaleatoria             | Adicional   | Búfer en RAM `virtual_led_state[9]` con barrido anti-_ghosting_ (~333 Hz por fila), antirrebote individual de 4 estados para 9 botones, semilla dinámica `HAL_GetTick()` + barajado _Fisher-Yates_ y tabla de dificultades (`difficulty_table`). |
<p align="center"><em>Tabla 2.7: Programación obligatoria y adicional del trabajo.</em></p>

---

# Capítulo 3: Diseño e implementación

En este capítulo se describen el diseño y la implementación del hardware y del *firmware* del trabajo, los problemas encontrados, los criterios utilizados y la justificación de las decisiones tomadas.

## 3.1 Arquitectura general

La figura 3.1 presenta el diagrama en bloques detallado del sistema, con los módulos implementados, las interfaces utilizadas y los niveles de tensión de cada sección.

[en proceso.]

<p align="center"><em>Figura 3.1: Diagrama en bloques detallado del sistema.</em></p>

## 3.2 Diseño de hardware

En esta sección se describe el diseño de hardware, desde el prototipado en *protoboard* hasta la placa base final.

### 3.2.1 Prototipado previo y criterio de montaje final

[en proceso.]

### 3.2.2 Etapa de pulsadores y retroiluminación

[en proceso.]

La tabla 3.1 resume el cálculo de la etapa de retroiluminación.

| Parámetro                                      | Valor |
| ---------------------------------------------- | :---: |
| Tensión de alimentación de la etapa [V]        |  ---  |
| Tensión directa del LED [V]                    |  ---  |
| Corriente de diseño por LED [mA]               |  ---  |
| Resistencia limitadora [Ω]                     |  ---  |
| Corriente máxima del pin GPIO [mA]             |  ---  |
| Corriente total con los 8 LEDs encendidos [mA] |  ---  |
<p align="center"><em>Tabla 3.1: Cálculo de la etapa de retroiluminación.</em></p>

### 3.2.3 Etapa del display

[en proceso.]

### 3.2.4 Etapa de alimentación

[en proceso.]

### 3.2.5 Etapas de los módulos de ampliación

[en proceso.]

### 3.2.6 Pinout del sistema

La tabla 3.2 lista la asignación de pines del microcontrolador STM32F103RB utilizada en el trabajo.

[en proceso.]

| Pin | Función                                                                           | Modo               |
| :-: | --------------------------------------------------------------------------------- | ------------------ |
|     | Botón de inicio                                                                   | Entrada digital    |
|     | Botones 1 al 8                                                                    | Entradas digitales |
|     | LEDs 1 al 8                                                                       | Salidas digitales  |
|     | SCL del display (I2C)                                                             | I2C                |
|     | SDA del display (I2C)                                                             | I2C                |
|     | [módulos de ampliación implementados: LDR, *buzzer*]                              |                    |
|     | [a completar cuando terminemos de definir por completo la distribución de pines.] |                    |
<p align="center"><em>Tabla 3.2: Pinout del sistema (STM32F103RB).</em></p>

### 3.2.7 Esquemático y fabricación de la placa

La figura 3.2 muestra el esquema eléctrico completo del sistema.

[en proceso.]

<p align="center"><em>Figura 3.2: Esquema eléctrico del sistema.</em></p>

### 3.2.8 Cableado e imágenes del montaje

La figura 3.3 muestra el cableado final del prototipo.

[en proceso.]

<p align="center"><em>Figura 3.3: Cableado final del prototipo.</em></p>

## 3.3 Diseño de firmware

En esta sección se describe el diseño del *firmware* del trabajo.

### 3.3.1 Arquitectura de ejecución

El *firmware* se desarrolló bajo el paradigma *bare metal*, del tipo *Event-Triggered System*, con un ejecutor cíclico (*super-loop*) cuya vuelta debe durar menos de 1 ms y un *tick* de 1 ms generado por el *callback* de SysTick.

El código se organizó de forma modular y con tareas no bloqueantes, siguiendo el esquema escrutar, procesar y actuar. La tabla 3.3.1 lista las tareas implementadas. [en proceso.]

| Tarea | Archivo | Período o activación | Función                                            |
| ----- | ------- | :------------------: | -------------------------------------------------- |
|       |         |                      | Escruta los pulsadores y genera eventos limpios.   |
|       |         |                      | Procesa los eventos y gestiona la partida.         |
|       |         |                      | Actúa sobre la retroiluminación de los pulsadores. |
|       |         |                      | Actualiza el puntaje y el estado en el display.    |
<p align="center"><em>Tabla 3.3.1: Tareas del sistema.</em></p>
[acá va a ir la descripción de las interfaces entre tareas (colas de eventos, estructuras y arreglos de estructuras).]

### 3.3.2 Máquina de estados del sistema

La máquina de estados principal se definió a partir de los casos de uso de la sección 2.2. 
- Estado de espera: sin partida en curso; se muestra el puntaje anterior o 0 y se espera el pulsador de inicio (caso de uso 1).
- Estado de juego: partida en curso; se generan estímulos, se evalúan las respuestas y se actualiza el puntaje (casos de uso 1 y 2).
- Estado de fin de partida: se detienen los estímulos, se apagan los LEDs, se descartan las pulsaciones y se muestra el puntaje final (caso de uso 3).

La figura 3.4 presenta el diagrama de estados del sistema.

[en proceso]
<p align="center"><em>Figura 3.4: Diagrama de estados del sistema.</em></p>

La tabla 3.4 resume los eventos y las transiciones entre estados.

| Estado origen  | Evento o condición             | Acción                                                                          | Estado destino |
| -------------- | ------------------------------ | ------------------------------------------------------------------------------- | -------------- |
| Espera         | Pulsador de inicio             | Reiniciar puntaje, iniciar temporizador de partida y generar el primer estímulo | Juego          |
| Juego          | Pulsador de inicio             | Ignorar el evento (flujo alternativo del caso de uso 1)                         | Juego          |
| Juego          | Pulsación correcta             | Sumar un punto y generar un nuevo estímulo                                      | Juego          |
| Juego          | Pulsación incorrecta           | Registrar el error y generar un nuevo estímulo                                  | Juego          |
| Juego          | Tiempo del estímulo agotado    | Descartar la oportunidad y generar un nuevo estímulo                            | Juego          |
| Juego          | Tiempo de partida agotado      | Apagar LEDs y mostrar puntaje final                                             | Fin de partida |
| Fin de partida | Pulsación de un botón de juego | Descartar la entrada (flujo alternativo del caso de uso 3)                      | Fin de partida |
<p align="center"><em>Tabla 3.3.2: Transiciones de la máquina de estados del sistema.</em></p>
### 3.3.3 Entradas y antirrebote

[implementado basado en los TPs de la cursada, a desarrollar.]

### 3.3.4 Generación de estímulos aleatorios

[lógica implementada en el código, descripción a desarrollar.]

### 3.3.5 Dificultad, puntuación y reglas del juego

[en proceso]

La tabla 3.3.3 resume los parámetros de juego implementados.

[valores definitivos a definir post pruebas.]

| Parámetro                                    | Valor |
| -------------------------------------------- | :---: |
| Duración de la partida [s]                   |       |
| Tiempo máximo de respuesta por estímulo [ms] |       |
| Tiempo entre estímulos [ms]                  |       |
| Puntos por acierto                           |       |
| Penalización por error                       |       |
| Niveles de dificultad                        |       |
<p align="center"><em>Tabla 3.3.3: Parámetros de juego.</em></p>

### 3.3.6 Display y menú interactivo

[en proceso]

### 3.3.7 Módulos de ampliación en el firmware

[en proceso]

### 3.3.8 Gestión de bajo consumo

[en proceso]

### 3.3.9 Fragmentos de código y repositorio

En el código 3.1 se muestra un fragmento relevante del *firmware*.

```c
/* [COMPLETAR: pegar solo las líneas que sea de interés explicar] */
```
<p align="center"><em>Código 3.1: [COMPLETAR: descripción del fragmento].</em></p>
El código fuente completo del trabajo se encuentra en el repositorio del proyecto [9], en el mismo *branch* que esta memoria.

## 3.4 Descripción del comportamiento

[por hacer cuando se terminen de definir las especificaciones de las secciones anteriores]

---
# Capítulo 4: Bibliografía y referencias

[1] Prime Time Amusements, "Whac-A-Mole SE" [Online]. Available: https://primetimeamusements.com/product/whac-a-mole/ [Accessed: Dec. 11, 2026].

[2] Google Play, "Búsqueda de aplicaciones: whack a mole" [Online]. Available: https://play.google.com/store/search?q=whack+a+mole&pli=1&c=apps [Accessed: Dec. 11, 2026].

[3] Apple App Store, "Búsqueda de aplicaciones: whack a mole" [Online]. Available: https://apps.apple.com/ar/iphone/search?term=whack%20a%20mole [Accessed: Dec. 11, 2026].

[4] Arm Education, *A Beginner's Guide to Designing Embedded System Applications on Arm Cortex-M Microcontrollers* [Online]. Available: https://www.arm.com/resources/education/books/designing-embedded-systems

[5] STMicroelectronics, *STM32F103x8, STM32F103xB Datasheet, DS5319* [Online]. Available: https://www.st.com/en/microcontrollers-microprocessors/stm32f103rb.html [Accessed: Dec. 11, 2026].

[6] STMicroelectronics, *RM0008 - Reference manual, STM32F101xx, STM32F102xx, STM32F103xx, STM32F105xx and STM32F107xx advanced Arm-based 32-bit MCUs* [Online]. Available: https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf [Accessed: Dec. 11, 2026].

[7] STMicroelectronics, *UM1724 - STM32 Nucleo-64 boards (MB1136) user manual, Rev. 17* [Online]. Available: https://www.st.com/resource/en/user_manual/DM00105823-.pdf [Accessed: Dec. 11, 2026].

[8] Texas Instruments, *PCF8574 Remote 8-Bit I/O Expander for I2C Bus, SCPS068K* [Online]. Available: https://www.ti.com/product/pcf8574 [Accessed: Dec. 11, 2026].

[9] C. Santander, T. Flores Quiroga y F. Itria, "Juego de reflejos con pulsadores retroiluminados" [Online]. Available: [COMPLETAR: link al repositorio].
