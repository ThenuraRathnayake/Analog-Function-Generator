<h1 align="center">Analog Function Generator</h1>

<p align="center"><strong>Four waveforms from a custom analog bench instrument.</strong></p>
<p align="center">Volt Vision · EN2091 Laboratory Practice and Projects · University of Moratuwa</p>

<p align="center">
  <a href="#how-it-works">How it works</a> ·
  <a href="#bench-results">Bench results</a> ·
  <a href="#hardware">Hardware</a> ·
  <a href="#design-files">Design files</a> ·
  <a href="docs/Report.pdf">Project report</a>
</p>

<p align="center">
  <img src="docs/images/completed-generator.jpg" width="650" alt="Completed analog function generator in its white enclosure beside an oscilloscope displaying a square wave">
  <br><em>The finished instrument on the test bench.</em>
</p>

Volt Vision designed and built a function generator for testing and debugging analog circuits. Select a sine, square, triangle, or sawtooth wave, then adjust its frequency and output level. The square-wave mode adds a duty-cycle control for varying pulse width.

| Feature | Project specification |
| --- | --- |
| Waveforms | Sine, square, triangle, sawtooth |
| Frequency range | 20 Hz to 20 kHz, as reported |
| Square-wave duty cycle | Reported range of 1–99%. The adjustment range narrows at higher frequencies. |
| Power rails | Regulated +12 V and −12 V |

## How it works

| Waveform | Circuit |
| --- | --- |
| **Triangle** | A TL072 Schmitt trigger switches an inverting integrator between rising and falling ramps. A timing capacitor and variable resistance set the frequency. |
| **Sawtooth** | A DC bias at the integrator makes one ramp slower than the other. Reversing the bias reverses the ramp direction. |
| **Square** | A comparator switches as the amplified ramp crosses an adjustable reference. Changing the reference sets the proportion of each cycle spent high. |
| **Sine** | A modified NE5532 Wien-bridge oscillator uses switched capacitor pairs to select the frequency range. |

The selected waveform passes through a common variable-gain amplifier and a complementary BD139/BD140 push-pull output stage.

## Bench results

The circuit was simulated in NI Multisim, prototyped on a breadboard, and implemented on custom PCBs. These oscilloscope captures show one measured operating point for each waveform.

| Square · 129.4 Hz | Triangle · 16.15 kHz |
| :---: | :---: |
| <img src="docs/images/square-wave.jpg" width="440" alt="Oscilloscope capture of a square wave at 129.4 Hz"> | <img src="docs/images/triangle-wave.jpg" width="440" alt="Oscilloscope capture of a triangle wave at 16.15 kHz"> |
| **Sawtooth · 2.481 kHz** | **Sine · 2.129 kHz** |
| <img src="docs/images/sawtooth-wave.jpg" width="440" alt="Oscilloscope capture of a sawtooth wave at 2.481 kHz"> | <img src="docs/images/sine-wave.jpg" width="440" alt="Oscilloscope capture of a sine wave at 2.129 kHz"> |

The square-wave duty-cycle test changed the measured duty cycle from **49.87% to 73.52%** while the frequency stayed near **130 Hz**.

<details>
<summary>View the adjusted duty-cycle capture</summary>

<br>

<img src="docs/images/duty-cycle.jpg" width="620" alt="Oscilloscope showing a square wave at approximately 130 Hz with a 73.52 percent duty cycle">

</details>

## Hardware

The **120 × 75 mm main PCB** carries the waveform and output circuits. The **50 × 30 mm power PCB** handles rectification, filtering, and voltage regulation with LM7812 and LM7912 regulators. Both boards are two-layer designs made in Altium Designer.

| Main PCB | Power PCB |
| :---: | :---: |
| <img src="docs/images/main-pcb.png" width="440" alt="Altium layout of the two-layer waveform generator PCB"> | <img src="docs/images/power-pcb.png" width="440" alt="Altium layout of the separate board for the regulated positive and negative 12-volt rails"> |

The [SolidWorks enclosure](enclosure-design/) houses both boards and provides front-panel access to the controls. The report includes an exterior render and a view of the internal layout.

## Design files

| File | Contents | Open with |
| --- | --- | --- |
| [Function generator simulation.ms14](Function%20generator%20simulation.ms14) | Circuit simulation for the four waveform modes and output circuitry | NI Multisim |
| [Function_Generator.PrjPcb](Main%20pcb/Function_Generator.PrjPcb) | Main board project, with its schematic and PCB layout in `Main pcb/` | Altium Designer |
| [power.PrjPcb](Power%20pcb/power.PrjPcb) | Power board project, with its schematic and PCB layout in `Power pcb/` | Altium Designer |
| [Enclosure design](enclosure-design/) | SolidWorks part files for the enclosure | SolidWorks |
| [Report.pdf](docs/Report.pdf) | Circuit derivations, test results, PCB layouts, and enclosure design | PDF viewer |

## Team

**Group 26** · Department of Electronic and Telecommunication Engineering, University of Moratuwa

| Member | Contribution |
| --- | --- |
| Jayasinghe L.K.M.S.S | Enclosure design and PCB assembly |
| Rathnayake R.M.T.D | Triangle and sawtooth simulation, PCB design |
| Thennakoon S.M.N.L | PCB assembly and enclosure design |
| Thennakoon T.M.D.N | PCB design and sine-wave simulation |

Figures and measurements are from the [project report](docs/Report.pdf).
