# Trabajo-SED grupo 11


| Trabajo | Placa / Entorno | Función principal |
| :--- | :--- | :--- |
| **Cerrojo de 4 dígitos** | STM32F407G-DISC1 · C / HAL | Lectura ADC, LCD 16x2, LEDs, PWM/buzzer, turnos, rondas y puntuación |
| **Controlador de ventilador** | Nexys A7 / 4DDR · VHDL | Modos (FSM), PWM, displays de 7 segmentos, barra de LEDs y etapa de potencia |

---
## Microcontroladores:
### Cerrojo digital en STM32 🔐

Proyecto de microcontroladores desarrollado sobre **STM32**. Consiste en un cerrojo de combinación de **4 dígitos** con feedback visual y sonoro, pantalla **LCD 16x2**, **multijugador por turnos**, **rondas** y **sistema de puntuación**.

### Descripción del funcionamiento
El sistema propone adivinar una clave secreta de 4 cifras dentro de un límite de intentos por ronda:

- **Selección de clave:** Cada dígito (`0`–`9`) se ajusta mediante potenciómetros conectados a canales **ADC**, mostrando la combinación en tiempo real en la pantalla LCD.
- **Comprobación y feedback:** Al pulsar el botón de comprobar, se evalúa cada posición y se muestra el resultado mediante **LEDs** y tonos en el **buzzer** (PWM).
- **Pistas:** Dispone de un botón de pista para obtener ayudas progresivas cuando se necesiten.
- **Rondas, turnos y puntuación:** Gestiona partidas por turnos y varias rondas, sumando puntos según el acierto, los intentos restantes y el uso de pistas, y mostrando el estado y los resultados en el LCD.

### Hardware utilizado
- Placa **STM32** (STM32F407G-DISC1).
- Potenciómetros (4 unidades para los 4 dígitos).
- Pantalla **LCD 16x2**.
- LEDs indicadores y resistencias limitadoras.
- Pulsadores (comprobación y pistas).
- Zumbador (buzzer) controlado por PWM.
- Protoboard y cables de conexión.

## VHDL:
### Controlador de ventilador 🪭

Diseño digital descrito en **VHDL** sobre la placa **Nexys A7 / 4DDR**. Consiste en un controlador de ventilador con regulación de velocidad mediante **PWM**, máquina de estados para los modos de operación, visualización en displays de 7 segmentos y barra de LEDs, y una etapa externa de conmutación de potencia.

### Descripción del funcionamiento
El sistema gestiona el giro del ventilador según el modo activo y muestra su estado en la placa:

- **Modos de operación (FSM):** Incluye reposo (`OFF` con PWM al 0 %), modo manual con selección de niveles de velocidad mediante pulsadores sincronizados y con detección de flanco, modo temporizador con cuenta atrás de apagado automático, y modo automático según temperatura/entrada.
- **Generación PWM y temporización:** Genera una señal modulada por ancho de pulso (PWM) sincronizada por reloj y contadores de tiempo para la velocidad y la cuenta atrás.
- **Interfaz en placa:** Muestra en los **displays de 7 segmentos** el nivel de velocidad, el modo activo o el tiempo restante de la cuenta atrás, y utiliza la **barra de LEDs** para indicar visualmente el nivel de potencia o velocidad aplicado.
- **Etapa de potencia:** Envía la señal PWM a través de un pin **Pmod** hacia un circuito externo en protoboard con transistor/MOSFET, resistencia y diodo de protección en antiparalelo, compartiendo masa común.

### Hardware utilizado
- Placa **Nexys A7 / 4DDR** (con pulsadores, LEDs de placa, displays de 7 segmentos y conectores Pmod).
- Ventilador DC externo.
- Transistor/MOSFET, resistencia y diodo de protección en antiparalelo.
- Fuente de alimentación externa y cableado en protoboard con masa común.
