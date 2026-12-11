# EEGBoard

A single-channel EEG acquisition board built from discrete components (no ADS1299-style integrated front end), designed as a learning-first project: every stage was simulated in LTspice before being built, and the analog chain was validated on a breadboard before moving to PCB.

Developed during my social service at the Laboratorio de Instrumentación Biomédica, ENES Juriquilla (UNAM), under the supervision of Dr. Octavio Díaz Hernández.

## Status

| Part | State |
| --- | --- |
| Analog front end (INA → HPF → LPF → notch → gain) | Simulated, and bench-tested on a breadboard (no RLD) |
| Full board: power, ADC, digital, RLD | Designed in KiCad, DRC clean, **not fabricated** |
| ADS8866 breakout board | Designed, not fabricated |
| Firmware (Raspberry Pi Pico W) | Prototyped, not included here yet |

## Signal chain

Input protection (47 kΩ series + bootstrapped BAV199 clamps) → **AD8221** instrumentation amp (G = 10) → DC-servo high-pass (~0.5 Hz, OPA140) → Sallen-Key Butterworth low-pass (~100 Hz) → active twin-T notch (60 Hz) → gain stage (G = 100, +1.67 V bias) → ADA4807-1 buffer → **ADS8866** 16-bit ADC → Pico W (Wi-Fi, 512 Hz).

Total gain is 1000, with the output centered in the ADC's 0–3.3 V range. A right-leg drive circuit runs in parallel to cancel common-mode (powerline) interference.

![Full-chain LTspice schematic](docs/images/full-chain-schematic.png)

Full-chain AC sweep (60 dB passband, 0.5–100 Hz, notch at 60 Hz) and transient response (10 µV input → ~20 mV p-p output around the 1.67 V bias):

![AC sweep](docs/images/full-chain-ac-sweep.png)
![Transient](docs/images/full-chain-transient.png)

*These plots predate the final protection and RLD values; the filter, gain and bias results are unchanged.*

## Bench results (breadboard, full analog chain, 2 mV p-p input)

| Frequency | Output | |
| --- | --- | --- |
| 10 Hz | ~2.0 V p-p | passband (G ≈ 1000) |
| 20–80 Hz | ~2.0–2.3 V p-p | flat |
| 200 Hz | ~1.0 V p-p | above the LPF cutoff |
| DC bias | 1.62–1.66 V | target 1.67 V |

The breadboard notch sat at ~50 Hz because of substitute resistors; the bench work also showed the notch resistors should be 51 kΩ rather than the 56 kΩ in the schematics.

## Board design notes

- 2-layer, 90 × 70 mm, single unbroken ground plane; placement runs AFE → ADC → digital → switching power to keep switching noise away from µV-level signals.
- Battery powered (LiPo → BQ24072 charger → TPS61023 boost → separate ±5 V analog LDO rails and a 3.3 V ADC rail).
- Patient-side current limits sized for IEC 60601-1 Type BF (47 kΩ on each input, 620 kΩ on the RLD output).

## Repository layout

```
hardware/eeg-acq-board/    KiCad 9 project, schematic PDF, JLCPCB BOM
hardware/ads8866-breakout/ ADC breakout board used for firmware bring-up
hardware/lib/              Project symbol/footprint library (imported with easyeda2kicad)
simulations/               LTspice files, one per stage (SIM001–SIM008) plus the full chain
```

## Safety

This is a research/learning prototype, **not a medical device**. The PCB has never been built or tested on a person. Galvanic isolation relies on battery-only operation: never connect the USB port or any mains-powered equipment while electrodes are on someone.

## License

CERN Open Hardware Licence v2, Permissive (CERN-OHL-P-2.0). See [LICENSE](LICENSE).
