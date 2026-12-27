# SDR-Preselector

A receive-only front end for SDRs, on two boards.

- **HF board:** switched band filters and a narrow clock-tuned stage for 0.1 to 30 MHz, with a
  straight-through output for HF-capable SDRs and a frequency-shifted output for SDRs that cannot
  tune HF. Works on its own.
- **Converter board:** up-converts 30 MHz to 2.5 GHz to a 3.5 GHz first IF, then down onto a fixed
  SAW filter (433.92, 915 or 1575.42 MHz).

A desktop app controls both through an ESP32-S3 over USB.

Status: design plan only. See [PLAN.md](PLAN.md).
