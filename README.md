## Amir Shraim

Independent researcher in **analog in-memory computing for AI**: how neural networks can run
reliably on chips that compute inside memory arrays, where wire resistance (IR drop), noise and
drift change the result.

### Preprint
**Where Does IR Drop Matter for Analog In-Memory Computing? A Circuit-Validated Design Map, and
the Limits of an Approximate IR-Drop Model** (Zenodo, 2026, not yet peer-reviewed)
[DOI: 10.5281/zenodo.24711651](https://doi.org/10.5281/zenodo.24711651) ·
[code and data](https://github.com/amirshraim/analog-irdrop-map)

- For the wires of analog AI chips built today, IR drop is small and standard noise-aware
  training is enough.
- When IR drop is strong, shorter arrays are the best single fix; training across a family of
  varied chips adds more only in that regime.
- A widely used fast IR-drop model matches a circuit simulator (ngspice) for weak IR drop but
  diverges for strong IR drop.

All results are from simulation checked against ngspice and published chip data, not from
measurements on a physical chip.

### Current focus
Studying published measured data from analog memory chips (programming accuracy, noise and
drift) to find behavior that current methods for analog AI do not yet account for.

### How I work
Hypotheses registered before each experiment · 5 seeds per comparison · open code and raw data ·
negative results reported.

### Looking for
- Groups with analog crossbar hardware (RRAM, PCM, Flash) to test these predictions on silicon.
- Research collaborations and data partnerships in analog in-memory computing for AI.

[LinkedIn](https://www.linkedin.com/in/amirshraim/) · amirjshraim@gmail.com
