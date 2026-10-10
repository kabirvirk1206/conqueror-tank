# conqueror-tank

An Elegoo Conqueror tank with an STM32 co-processor added. The kit's Arduino Uno and shield keep driving the tracks; a Nucleo-F401RE decodes my Flipper Zero's IR buttons, fires a laser, and sends drive commands to the Uno over UART.

<!-- photo:start -->
<!-- photo:end -->

<!-- results:start -->
<!-- results:end -->

## How it works

```
Flipper Zero --IR--> VS1838B --> STM32 (TIM input capture, NEC decode)
                                   |  MOVE:100,80;FIRE:1\n      --> KY-008 laser
                                   v
                     Uno (software serial) --> kit shield --> track motors
```

- **IR decode.** VS1838B into timer input capture at a 1 µs tick; NEC frames decoded to address + command.
- **UART link.** STM32 TX goes straight to the Uno. The Uno's 5 V TX comes back through a 1 kΩ / 2 kΩ divider into a 5 V-tolerant STM32 pin. Protocol in [docs/protocol.md](docs/protocol.md).
- **Failsafe.** The Uno parses whole lines without blocking and stops the motors if no valid command arrives for 500 ms.
- **Kit controls still work.** The original sketch stays; the parser is added alongside it.
- **Power.** Shield 5 V into the Nucleo's E5V (JP5 moved); all grounds joined.

## Hardware

| Part | Notes |
|---|---|
| Elegoo Conqueror kit | Uno, shield, motors, battery pack |
| NUCLEO-F401RE | co-processor |
| VS1838B | IR receiver |
| KY-008 | laser, on a GPIO (2N2222 if it draws over 20 mA) |
| Flipper Zero | IR remote |
| 1 kΩ + 2 kΩ | Uno TX divider |
| Foam tape or standoffs | mounting the Nucleo |

PA4/PA5 aren't 5 V tolerant.

## Build and run

- `stm32/`: open in STM32CubeIDE, build, flash over the ST-LINK. Debug prints on USART2 (PuTTY).
- `arduino/`: open the sketch in the Arduino IDE and upload to the Uno.

## Verification

- Button-to-motion latency on the logic analyzer (20 presses).
- IR decode success rate (50 presses).
- Failsafe stop time after commands stop (10 tries).

## Photos and captures

<!-- tank with the Nucleo mounted, driving from the Flipper, latency capture, demo video link -->

## Repo layout

```
stm32/    IR decode, laser, UART
arduino/  kit sketch + command parser
docs/     protocol spec, wiring, photos
```
