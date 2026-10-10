# UART protocol (STM32 -> Uno)

One ASCII line per command, ending in `\n`:

```
MOVE:<left>,<right>;FIRE:<0|1>
```

- `left`, `right`: track speed, -255..255 (sign is direction)
- `FIRE`: 1 turns the laser on (handled on the STM32 side, sent for logging)

Example: `MOVE:100,80;FIRE:1`

## Link

- STM32 TX -> Uno software-serial RX (direct, 3.3 V is read as high by the Uno)
- Uno TX -> 1 kΩ / 2 kΩ divider -> 5 V-tolerant STM32 RX
- Grounds joined

## Failsafe

The Uno parses whole lines without blocking. If no valid line arrives for 500 ms it stops both motors.
