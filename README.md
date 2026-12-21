# Adjustable Electronic Fuse for a Dual-Channel Lab Power Supply

An academic hardware project developed for the Fundamental Electronics Lab and Lab Expo 2026–2027 at Antonine University.

**Team:** Sara Salman and Batoul Atris

## Motivation

The project explores an add-on protection circuit for a dual-channel regulated laboratory power supply. Its purpose is to provide an adjustable overload threshold, an early warning indication, and a latching cutoff that requires manual reset, without redesigning the original regulator circuit.

## Proposed operating states

| State | Intended behavior |
| --- | --- |
| Normal | The output remains active below the warning threshold. |
| Warning | A yellow LED indicates that current is approaching the selected trip limit. |
| Tripped | The output is disconnected, a red LED and buzzer indicate the fault, and the latch remains active until reset. |

## Fundamentals applied

- Ohm's law and shunt-based current sensing
- Operational amplifier gain and threshold comparison
- MOSFET switching
- SCR latching and manual reset
- Voltage regulation
- PCB layout and board assembly

The design uses an LM324, a current-sensing resistor, an IRFZ44N MOSFET, an SCR, an LM317 auxiliary regulator, and visual/audible indicators. Two protection PCBs are intended to support the two adjustable channels.

## Documentation

- [Lab Expo project presentation (PPTX)](docs/Electronic_Fuse_Lab_Expo_2026_2027.pptx): motivation, proposed hardware stages, circuit schematics, PCB layout, components, and demonstration sequence.

## Project status

This repository documents the academic design and prototype protection boards, with a proposed integration into a dual-channel power supply. The presentation lists design targets and the planned demonstration; it does not constitute independently verified performance measurements or proof that the complete power supply has been integrated and tested.

The presentation is included as supplied by the project author. No CAD source or measured test log was supplied for this portfolio package. This is educational documentation, not an independently certified hardware product or a standalone construction guide.
