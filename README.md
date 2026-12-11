# Exoskeleton Power Distribution Board

Jasmeh Singh's Rev C power distribution board design for a four-actuator lower-limb exoskeleton research prototype. The board combines two series 3S battery inputs into a managed 6S bus with per-pack monitoring, precharge, four fused outputs, a hardware enable interface, and brake switching.

**Status: engineering prototype. Not a manufacturing or powered-system release.** No current rating, battery protection performance, or human-worn safety is established by this repository.

## Open the design

Use KiCad 10.0.5 with its standard symbol and footprint libraries installed. Open [ExoPDB_RevC_Power.kicad_pro](hardware/ExoPDB_RevC_Power.kicad_pro). The schematic, routed board, custom design rules, and matching project-local libraries are in the same folder. Keep these files and folders together.

## Validation

On December 10, 2026 (Pacific time), KiCad 10.0.5 reported **0 schematic ERC violations, 0 PCB rule violations, 0 unconnected items and 0 schematic-to-PCB parity issues**. These checks do not qualify actual components or a fabricated assembly. No physical testing was performed.

Still open: physical qualification of startup and protection behavior, temperatures, fault interruption, and energy absorption. Intermediate variants, supplier quotes, vendor archives and fabrication outputs are not included here.

## Credits

Project design: Jasmeh Singh. Standard KiCad symbols and footprints, including those embedded in the project files, come from the [KiCad libraries](https://www.kicad.org/libraries/), which have their own [license and exception](https://www.kicad.org/libraries/license/). Component names identify parts in the design; they do not indicate vendor endorsement.
