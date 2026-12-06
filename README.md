# Disco House

A small tent house that throws a party when you open its gate. While the
gate is closed, the tent glows a soft orange. Open it and the light ring
switches to disco patterns, a disco ball swings on a servo, and a song plays.
A light sensor separately changes an LED strip: plain white in a bright room,
moving colours in a dark one.

Runs on an **Adafruit Feather RP2040 Prop-Maker** with **CircuitPython 10**.
All the code is in [`code.py`](code.py).

`TODO(you):` add a photo or short video of the house, and say which class or
brief this was for.

## How it behaves

| Sensor reading | What happens |
|---|---|
| Ultrasonic distance **above 15 cm** for 5 readings in a row | gate counts as open: ring plays disco patterns, servo swings 10°–170°, song loops from the start |
| distance **15 cm or less** for 5 readings in a row | gate counts as closed: song stops, servo returns to 90°, ring glows orange |
| no echo | ignored (the gate keeps its last state) |
| photocell: bright room | RGBW strip shows white |
| photocell: dark room | RGBW strip shows moving rainbow colours |

The ring cycles through three patterns, three seconds each: a rainbow spin,
random sparkles and chasing dots.

## Parts and wiring

| Part | Connection |
|---|---|
| HC-SR04 ultrasonic sensor | TRIG → D10, ECHO → 1 kΩ / 2 kΩ divider → D11, VCC → BAT, GND → GND |
| Servo (disco ball) | Prop-Maker 3-pin servo header |
| 12-LED NeoPixel ring | Data → 330 Ω → D9, power → BAT |
| 8-LED RGBW strip | Data → 330 Ω → D6, 5V → BAT |
| Speaker | Prop-Maker speaker terminal (built-in amplifier) |
| Photocell | one leg → A1, other leg → GND (no resistor; uses the internal pull-up) |

## Run it

1. Install CircuitPython 10 on the Feather.
2. Copy these libraries into `lib/` on the CIRCUITPY drive:
   `adafruit_hcsr04.mpy`, `adafruit_motor/`, `neopixel.mpy`, `adafruit_pixelbuf.mpy`.
3. Put one `.mp3` or `.wav` file in the top folder of the drive. The code
   plays the first one it finds (alphabetically).
4. Copy `code.py` to the drive. It starts on its own. Open the serial
   console to see a status line twice a second (distance, gate, room,
   echoes received / pings sent).

All the numbers you might want to change (distance, how many readings,
servo swing, brightness, colours, volume) are in the `SETTINGS` block at the
top of `code.py`.

## Design choices visible in the code

- **Each part starts on its own.** `start_part` wraps every sensor and
  output in a `try`. If one is missing or wired wrong, the console prints
  `PROBLEM` and the rest of the house still works.
- **The ultrasonic reading is filtered.** One ping every 70 ms, the median
  of the last 5 good readings, and a state change only after 5 readings in a
  row agree. See [LEARNING.md](LEARNING.md) for why.
- **The song is opened once** and started or stopped on a mixer voice,
  instead of reopening the file each time the gate opens.

`TODO(you):` what went wrong while building it? (The code hints at some
problems: echoes bouncing around the tent, the photocell reading backwards
(`FLIP_PHOTOCELL`), "no echo" readings. Say which of these actually happened.)

`TODO(you):` if you used AI coding assistants on this, add the line "Built with help from AI coding assistants."
