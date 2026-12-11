# LED I–V Curve Tracer (Raspberry Pi Pico W)

A small instrument that measures the current–voltage (I–V) curve of an LED, built on a breadboard with a Raspberry Pi Pico W. I used it to compare blue, red and green LEDs and to check the measured curves against the Shockley diode equation.

![Turning the knob sweeps the LED from off to fully on](images/demo.gif)

*Turning the knob sweeps the voltage and the blue LED lights up. [Full video](images/demo.mp4)*

![Circuit schematic](images/schematic.png)

## How it works

The Pico can only measure voltage, so current is measured with a **sense resistor**. A knob (potentiometer) sets a voltage between 0 and 3.3 V. That voltage drives a 220 Ω resistor in series with the LED. The Pico reads the voltage on both sides of the resistor with two ADC inputs:

- **A (GP26):** voltage before the resistor
- **B (GP27):** voltage across the LED

Ohm's law gives the current: **I = (V_A − V_B) / 220 Ω**. Each data point averages 50 ADC readings to reduce noise. Turning the knob slowly from low to high sweeps out the whole curve.

## Results

| LED | Photon energy (1240 / λ) | Turn-on voltage (at 0.1 mA) | Ideality factor n |
|---|---|---|---|
| Blue (~470 nm) | 2.64 eV | 2.53 V | 1.73 |
| Green (~570 nm) | 2.18 eV | 1.86 V | 1.64 |
| Red (~625 nm) | 1.98 eV | 1.76 V | 1.80 |

Each LED was swept once, 150 points per sweep. The ideality factor comes from a straight-line fit of ln(I) against V between 0.05 and 1 mA (19 to 34 points per LED).

![I-V curves](plots/iv_linear.png)
![I-V curves, log scale](plots/iv_log.png)

**What the data shows**

1. **Turn-on voltage follows photon energy.** A higher-energy (bluer) photon needs a larger band gap, so more voltage is needed before current flows. Blue turns on about 0.7 V above red and green, and green turns on 0.1 V above red, the same order as their photon energies. Turn-on sits a little below the photon energy because some current already flows before the LED is fully on.
2. **The current is exponential, as the diode equation predicts.** On a log scale, the I–V curve becomes a straight line over about two decades of current, matching I = I_S · e^(qV / nkT).
3. **Ideality factor between 1.6 and 1.8.** From the slope of that line, n falls between the two textbook limits. n = 1 means current from carriers diffusing across the junction; n = 2 means current from electrons and holes recombining inside the junction. Values in between mean both are happening, with recombination contributing a large share.
4. **The 3.3 V supply sets the maximum current.** With the knob all the way up, the LED and resistor share 3.3 V. Blue drops about 2.7 V itself, leaving about 0.6 V across 220 Ω, so it tops out near 2.7 mA, while red and green reach about 5.9 mA.

## Limitations

- **Noise floor of about 4 µA.** The ADC resolves about 0.8 mV, and 0.8 mV across 220 Ω is about 4 µA, so smaller currents are lost in noise (gray band in the log plot). A larger sense resistor would lower the floor at the cost of a smaller maximum current.
- **Wavelengths are typical values** for these LED colors, not measured.
- **Temperature is assumed** to be room temperature (kT/q = 25.85 mV), which sets the value of n.
- **The sweep is manual**, so point spacing is uneven, and each LED was measured in a single sweep.

## Repository

| Path | What it is |
|---|---|
| `pico/curve_tracer.py` | MicroPython code for the Pico (run with Thonny) |
| `analysis/analyze.py` | Python analysis: turn-on voltage, ideality factor, plots |
| `data/` | Raw measurements, one CSV per LED |
| `plots/` | Figures made by the analysis script |

**To reproduce:** wire the circuit above, run `pico/curve_tracer.py` in Thonny while turning the knob slowly from low to high, and save the printed output as `data/<color>.csv`. Then run `python analysis/analyze.py`.

## Next steps

- Swap in a 10 kΩ sense resistor to push the noise floor down about 45×.
- Replace the knob with a PWM output and an RC filter so the Pico sweeps the voltage on its own.
- Heat the LED and measure how the turn-on voltage shifts with temperature.

*Built December 2026 by Aaron Suh, Texas A&M University.*
