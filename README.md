# ANIKA Virtual Physics Lab: Experiment 01, Vernier Callipers

An offline, interactive Vernier callipers practical for I PUC physics students, by **ANIKA E Solutions**. It is a single HTML file with no installation, server or internet connection needed.

## Practicals included

| Task | Measurements | Part of the callipers | Result |
|---|---|---|---|
| Small cylinder or sphere | Diameter | Lower jaws | Mean diameter |
| Rectangular block of known mass | Length, breadth, height | Lower jaws | Volume and density |
| Calorimeter | Internal diameter, internal depth | Upper jaws, depth rod | Volume |

## Features

- Draggable sliding jaw, with fine adjustment in 0.01 cm steps
- Magnified main and vernier scale for reading
- Positive, negative, nil or hidden random zero error
- Student enters the zero error, MSR and CVD, and the app checks them
- At least three trials for each dimension
- Mean, sample standard deviation and half-range
- Journal saved in the browser, with CSV export, JSON backup and printing
- Procedure and viva questions from the lab manual

## Getting started

1. Download or clone this repository.
2. Open `ANIKA_Vernier_Callipers_Experiment_01.html` in a modern browser such as Chrome or Edge.

## How to use

1. Choose a practical.
2. Close the jaws, read the zero error and enter it.
3. Place the specimen and move the jaw until it stops in contact.
4. Confirm gentle contact.
5. Read the MSR and coinciding vernier division (CVD), then check the reading.
6. Record the reading and repeat until every dimension has three trials.
7. Review the result, then print or export the journal.

## Formulae

- Least count = 1 MSD − 1 VSD = 0.01 cm (10 VSD = 9 MSD)
- Total reading (TR) = MSR + (CVD × LC)
- Corrected reading = TR − zero error
- Density: ρ = m / (l × b × h)
- Volume of calorimeter: V = πD²h / 4

## Notes

- Specimen sizes and zero errors are simulated values, and the drawing is schematic.
- The journal stays in the browser's local storage on that device.
- This is an educational build. A physics lecturer should verify it before classroom use.
- Based on the I PUC Physics Lab Manual, Experiment 01.
