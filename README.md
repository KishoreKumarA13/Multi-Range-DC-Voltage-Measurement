# Multi-Range DC Voltage Measurement Using LM741

**Project period:** April 2025  

**Course:** Electronics for Analog Signal Processing – 2  
**Project type:** Hardware mini project

> **Design status:** The repository contains the original 1 V / 5 V / 10 V / 13 V prototype material. The revised 1 V / 2 V / 5 V / 10 V gain plan below is a redesign proposal; it has not yet been simulated or rebuilt. Treat the updated schematic as a design reference until the revised circuit is validated.

## Project overview



This project explores an LM741-based DC voltage measurement circuit. The repository includes the original prototype and a proposed redesign targeting a **10 V output at full scale** for each selectable range. The redesign has not yet been simulated or rebuilt.

## Original prototype



These images show the original circuit and hardware prototype.

![Original circuit schematic](images/circuit_diagram.jpeg)

![Original hardware setup](images/hardware_setup.jpg)

## Proposed redesign — not yet built or validated

The following schematic is a conceptual redesign proposal, not a depiction of the original hardware and not a Proteus project.

![Proposed revised LM741 range schematic](images/circuit_diagram_revised.svg)

## Design challenge and proposed fix

The original design used gains of 11.00, 2.43, 2.00 and 1.77 for 1 V, 5 V, 10 V and 13 V ranges. At full scale, those settings require approximately 11 V, 12.14 V, 20 V and 23.0 V at the output. With ±15 V supplies, the LM741 output swing is specified around ±12 V minimum and ±14 V typical under the datasheet's stated load conditions. The 20 V and 23 V targets exceed the available positive swing. The 5 V target slightly exceeds the ±12 V minimum swing specification, although it is below the ±14 V typical value; actual clipping depends on load and device. See the [TI LM741 datasheet](https://www.ti.com/lit/ds/symlink/lm741.pdf).

The redesign uses one 10 V full-scale output target:

| Input range | Target gain | Rf | Rg (nominal) | Ideal Vout at full scale |
| --- | ---: | ---: | ---: | ---: |
| 1 V | 10 | 10 kΩ | ≈1.111 kΩ (1 kΩ + trim) | 10 V |
| 2 V | 5 | 10 kΩ | 2.50 kΩ (trim-adjusted) | 10 V |
| 5 V | 2 | 10 kΩ | 10.0 kΩ | 10 V |
| 10 V | 1 | 10 kΩ | Open (follower configuration) | 10 V |

For 1 V, adjust total Rg close to 1.111 kΩ for gain 10.00. Trim 2.50 kΩ as needed for tolerance. The LM741 is not rail-to-rail; keep load and supply within datasheet limits. To measure above 10 V, add a calculated input divider and include its ratio in calibration.

## Working principle

~~~text
Av = 1 + (Rf / Rg)
Vout = Av × Vin
~~~

A rotary selector chooses the gain-setting branch. In the 10 V range, the Rg branch is open so the amplifier operates at approximately unity gain. Calibrate resistor values and meter scale after rebuilding.

## Components and pinout notes

| Component | Revised design / prototype note | Quantity |
| --- | --- | ---: |
| Operational amplifier | LM741 / IC 741 | 1 |
| Feedback resistor Rf | 10 kΩ | 1 |
| Range-setting Rg | ≈1.111 kΩ, 2.50 kΩ trim, 10 kΩ, open | 1 selector set |
| Rotary selector switch | Four positions | 1 |
| Input adjustment potentiometer RV5 | 1 kΩ in existing schematic | 1 |
| Input resistor R2 | 15 kΩ in existing schematic | 1 |
| Meter | Digital multimeter, 0–20 V DC range (as shown in photo) | 1 |
| DC supply | ±15 V | 1 |
| Breadboard and wires | As required | — |

The original report may list parts from the earlier design. It is kept as submitted; use this table for the proposed gain plan.

## Original simulation and hardware readings

These readings belong to the original gain network and **do not validate the revised design**. The 5 V, 10 V and 13 V rows used a 1 V input, so they do not show those ranges at full scale.

### Original simulation results

| Original range | Rg | Vin | Simulated Vout | Gain |
| --- | ---: | ---: | ---: | ---: |
| 1 V | 1 kΩ | 0.100 V | 1.10 V | 11.00 |
| 5 V | 7 kΩ | 1.000 V | 2.43 V | 2.43 |
| 10 V | 10 kΩ | 1.000 V | 2.00 V | 2.00 |
| 13 V | 13 kΩ | 1.000 V | 1.77 V | 1.77 |

### Original hardware results

| Original range | Applied Vin | Measured Vout | Calculated Vout | Reported error |
| --- | ---: | ---: | ---: | ---: |
| 1 V | 0.100 V* | 1.09 V | 1.10 V | 0.91% |
| 5 V | 1.000 V | 2.41 V | 2.43 V | 0.82% |
| 10 V | 1.000 V | 1.98 V | 2.00 V | 1.00% |
| 13 V | 1.000 V | 1.77 V | 1.77 V | 1.13% |

*Verify the 1 V input and reported 13 V error against the original lab records.

## Revised validation plan

The revised circuit still needs Proteus simulation and bench testing. Record readings at 0%, 25%, 50%, 75% and 100% full scale in each range, then plot measured Vin versus Vout and calculate error.

| Range | Vin test points (0%, 25%, 50%, 75%, 100%) | Ideal Vout points |
| --- | --- | --- |
| 1 V | 0, 0.25, 0.50, 0.75, 1.00 V | 0, 2.5, 5.0, 7.5, 10 V |
| 2 V | 0, 0.50, 1.00, 1.50, 2.00 V | 0, 2.5, 5.0, 7.5, 10 V |
| 5 V | 0, 1.25, 2.50, 3.75, 5.00 V | 0, 2.5, 5.0, 7.5, 10 V |
| 10 V | 0, 2.50, 5.00, 7.50, 10.00 V | 0, 2.5, 5.0, 7.5, 10 V |

No revised measurements or plot are available yet. A Proteus project (.pdsprj) is not present; add the actual project after rebuilding and simulation.

## Limitations and future work

- LM741 output swing and input common-mode range limit the usable range.
- Proposed resistor values, trim settings, and 10 V output target need simulation and bench validation.
- Manual range selection is required; resistor tolerance and input offset affect accuracy.
- The circuit measures DC only. Inputs above 10 V need a designed divider and recalibration.
- A future Arduino or ESP32 with OLED and auto-ranging could be explored. Scale the input to the ADC's permitted voltage first.

## Project structure

~~~text
Multi-Range-DC-Voltage-Measurement/
├── README.md
├── docs/
│   └── Multi_Range_DC_Voltage_Measurement_Circuit_Report.pdf
└── images/
    ├── circuit_diagram.jpeg                 # Original prototype schematic
    ├── circuit_diagram_revised.svg          # Proposed redesign
    └── hardware_setup.jpg                   # Original hardware prototype
~~~

## Contributors

**Kishore Kumar A**  
Department of Instrumentation Engineering, Madras Institute of Technology, Anna University, Chennai

**Dravid Anand D**  
Department of Instrumentation Engineering, Madras Institute of Technology, Anna University, Chennai

**Project guide:** Dr. Sabitha Ramakrishnan, Department of Instrumentation Engineering, Anna University

## Project report

The submitted report is available at [docs/Multi_Range_DC_Voltage_Measurement_Circuit_Report.pdf](docs/Multi_Range_DC_Voltage_Measurement_Circuit_Report.pdf). It documents the original submission and has not been revised for this proposal.

## Project type

**Hardware Mini Project** for **Electronics for Analog Signal Processing – 2**.
