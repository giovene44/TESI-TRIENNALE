# Bachelor's thesis: SiPM readout channels for cosmic muon detection

Code, simulations, measurements and LaTeX sources of my Bachelor's thesis in Computer Engineering at the University of Bergamo (A.Y. 2023/2024).

**Title:** *Progetto e caratterizzazione di canali di lettura per SiPM impiegati nella rivelazione di muoni da radiazioni cosmiche* (Design and characterization of readout channels for SiPMs used in the detection of muons from cosmic radiation). The thesis is written in Italian.

**Thesis:** [`Tesi_Triennale_Giorgio_Venezia.pdf`](Tesi_Triennale_Giorgio_Venezia.pdf)

## The project

The goal is a low-cost system that detects cosmic muons, inspired by the MuonPi initiative. A scintillator turns a passing muon into light. A silicon photomultiplier (SiPM) detects that light, and a readout circuit amplifies the signal.

1. **Characterization of the SiPM**: current-voltage curves, operating point and signal analysis.
2. **Design of the readout circuit**: a preamplifier based on the BGA614, analysed at DC, in small signal and in the time domain with LTspice, then laid out as a PCB.
3. **Muon detection**: acquisition of waveforms with an oscilloscope, then analysis of the pulse amplitudes and a Landau fit.

## What is in the repository

| Folder | Content |
| --- | --- |
| `tesi_Giorgio_Venezia/` | LaTeX sources and figures of the thesis |
| `script/caratterizzazione_sipm/` | Python control of the Keysight N6705C power supply and analysis of the SiPM I-V data |
| `script/controllo_scintillatore/` | Same, for the scintillator |
| `script/analisi_muoni/` | Analysis of the muon waveforms (notebooks, Landau fit) |
| `script/grafici.ipynb` | Notebook producing the thesis plots |
| `simulazione_preamp/`, `LTSpice_Progetto_PSE_Venezia_Giorgio_1080030/`, `prova_simulazione_preamp_con_bjt*/`, `Circuito per pdl/`, `LMH6550/` | LTspice schematics and simulations of the readout circuit |
| `muons/` | Analysis of an earlier muon run |

## Using the data

The raw oscilloscope waveforms are about 200 MB of text files, so they are shared as zip archives in `script/analisi_muoni/data/`. Unzip them in the same folder before running the notebooks.

## Building the thesis

```bash
cd tesi_Giorgio_Venezia
latexmk -pdf main.tex
```

## Notes

- The University of Bergamo logos in the figures belong to the University.
- Datasheets and the MuonPi material that the thesis builds on are not included. See the references in the thesis.

## Author

**Giorgio Venezia**

- [LinkedIn](https://www.linkedin.com/in/giorgio-venezia-616053356/)
- [GitHub](https://github.com/giovene44)