# SDR-Preselector

A receive-only front end for wideband SDRs. It up-converts 30 MHz to 2.5 GHz to a 3.6 GHz first IF,
then down-converts onto a fixed SAW filter (433.92 or 1575.42 MHz), so the SDR only sees a narrow
slice of spectrum. An ESP32-S3 controls the two synthesizers, the filter bank and the attenuator.

Status: design plan only. See [PLAN.md](PLAN.md).
