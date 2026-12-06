# LEARNING.md

Why `code.py` does what it does. Line references are to the function names.
`TODO(you):` marks reasons only I can give.

## Ultrasonic sensor: from noisy pings to "open" or "closed"

The HC-SR04 sends a 40 kHz click and times the echo. Distance in cm is the
echo time × the speed of sound ÷ 2 (there and back). The `adafruit_hcsr04`
library does that maths; `sonar.distance` returns cm.

Problems and how the code handles each:

| Problem | Fix in the code |
|---|---|
| Pinging too often: the previous ping's echo is still bouncing around inside the tent and gets read as the new one | `PING_GAP = 0.07` s between pings (the sensor needs about 60 ms) |
| No echo at all (timeout) raises `RuntimeError` | `ping()` catches it and returns `None` |
| Impossible values | anything ≤ 0 or > 400 cm is thrown away (400 cm is the sensor's rated range) |
| Single wild readings | `get_distance()` keeps the last 5 good readings and returns the **median** (sort, take the middle). One outlier cannot move a median of 5, while it would drag an average. |
| Stale readings | if there has been no good reading for 0.5 s, the history is cleared and the distance is `None` |
| Flicker around 15 cm | the gate only changes state after `CONFIRM_READINGS = 5` readings in a row disagree with the current state; any agreeing reading resets the count |

So a real change takes about 5 × 70 ms ≈ 0.35 s to be accepted. That is
quick enough to feel instant when you open the gate, and slow enough that a
hand passing by does not start the party.

`NO_ECHO_MEANS_OPEN = False`: a missing echo keeps the current state instead
of counting as "open". The settings comment calls this the safer choice: a
lost echo should not start the music by itself.

`TODO(you):` how did you choose 15 cm? (Is it the distance from the sensor
to the closed gate plus a margin?)

## Why the ECHO pin has a voltage divider

The HC-SR04 runs from the battery (`VCC → BAT`) and its ECHO output swings
up to that voltage. The RP2040's pins only take 3.3 V. A 1 kΩ / 2 kΩ divider
outputs 2/3 of its input, which brings ECHO down to a safe level for D11.

## Photocell with no resistor

A photocell is a resistor whose resistance drops in bright light. Normally
you pair it with a fixed resistor to make a voltage divider and read it with
the ADC. Here, one leg goes to A1 and the other to ground, and A1 is set as a
**digital input with the internal pull-up** turned on:

- dark: the photocell's resistance is high, the pull-up wins, A1 reads
  `True` (high);
- bright: the resistance drops, the pin is pulled to ground, A1 reads
  `False` (low).

So `is_bright()` returns `not photocell.value`. This gives only bright/dark,
not a level, and where the switch-over happens depends on the photocell and
the pull-up's value. `FLIP_PHOTOCELL` swaps the result if it comes out
backwards.

## Data resistors and power

- **330 Ω on each NeoPixel data line** protects the first LED's input from
  ringing and spikes on the data line (Adafruit's standard advice).
- `board.EXTERNAL_POWER` is switched on at start-up because, on the
  Prop-Maker Feather, the servo header and the speaker amplifier share a
  power rail that is off until you enable it.

## Servo swing

`angle = 90 + 80 × sin(t × 2.5)`. A sine wave moves smoothly and slows down
at the ends like a pendulum, instead of jerking back and forth. With speed
2.5 rad/s, one full swing (there and back) takes 2π / 2.5 ≈ 2.5 s. The range
10°–170° stays inside the servo's 0°–180°.

## Colours

`colorwheel(n)` maps 0–255 to a rainbow. Adding `i × 256 / pixel count`
spreads one full rainbow around the ring or strip, and adding a term that
grows with time makes it rotate. The RGBW strip needs `(r, g, b, w)`, so the
code unpacks the wheel's 24-bit colour with bit shifts
(`(c >> 16) & 255` is red, and so on) and sets white to 0.

## Audio

The song is opened once in `setup_song()` and fed through an `audiomixer`
that always runs. Opening and closing an MP3 decoder every time the gate
opens costs memory and can glitch, so instead the mixer's voice is started
(`loop=True`, always from the beginning) and stopped. `song_mixer` is kept in
a global so CircuitPython's garbage collector cannot free it while it plays.
