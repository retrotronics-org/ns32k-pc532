# NS32K hardware — PC532

An EAGLE CAD reproduction of the PC532, a community-built motherboard based on
National Semiconductor's Series 32000 (NS32K) processor family.

The original PC532 was designed by George Scolaro and Dave Rand in 1989–1990.
It was distributed with hardware documentation so that enthusiasts could assemble
their own systems. This repository preserves the Retrotronics CAD reproduction,
not a new processor design or the original designers' CAD files.

## PC532 architecture

The historical PC532 uses a 25 MHz NS32532 CPU with an integrated MMU and an
NS32381 floating-point coprocessor. It fits a PC/AT case and includes an
NS32202 interrupt controller, DRAM, monitor ROM, SCSI interfaces and eight
serial channels. Operating systems ported to the original hardware include
MINIX and NetBSD.

| Subsystem | Hardware |
| --- | --- |
| CPU / FPU | NS32532 / NS32381 |
| Interrupt controller | NS32202 |
| Memory | Eight 30-pin SIMM positions; original design supported configurations up to 32 MiB |
| Storage | DP8490 and AIC6250 SCSI controllers |
| Serial I/O | Four dual UARTs, eight serial channels |
| Glue logic | Six programmable logic devices (PALs) |
| PCB | PC/AT-style outline, 13.5 × 8.5 in (342.9 × 215.9 mm), with corner cutout |

## Design files

The schematic and board are in EAGLE 7.7.0 XML format. The drawings carry the
revision marking **1D+**.

| File | Description |
| --- | --- |
| [pc532/pc532.sch](pc532/pc532.sch) | Ten-sheet EAGLE schematic |
| [pc532/pc532.brd](pc532/pc532.brd) | Matching EAGLE PCB layout; six-layer stack configured in the design rules |
| [pc532/pc532_pals.pdf](pc532/pc532_pals.pdf) | Historical PAL equations and update notes for DEC32, DRAMC, DRAMEN, PARITY, SCSI and WAIT |

### Schematic sheets

1. Clock, CPU, FPU
2. Interrupt controller, EPROM and DRAM control
3. DRAM address multiplexers and buffers
4. Buffers and drive SCSI
5. SCSI and bus connectors
6. Serial channels
7. Serial channels
8. DRAM array
9. Bypass capacitors and connectors
10. DRAM parity

## Working with the files

Open the schematic and its matching board together in a compatible EAGLE
installation. Keep their base filenames identical to preserve the
schematic/board association. Device and package definitions are embedded in
the design files.

Run EAGLE's electrical and design-rule checks before exporting any fabrication
data. As supplied, the board XML contains three unrouted (layer 19) segments
on net A18; investigate these with RATSNEST and the schematic rather than
assuming the layout is complete. Review the routing, footprints, clearances,
layer stack and power/ground connections against the historical documentation.

The PAL PDF contains equations, not ready-to-program JEDEC files. Firmware,
fabrication outputs, a verified assembly BOM and programmed PAL images are
not included in this snapshot.

## Project status

This is an archival/work-in-progress CAD reproduction. Fabrication and
functional validation status have not been established from the available files.
Do not treat these files as a verified manufacturing release.

## Provenance and references

- [Retrotronics legacy SVN project](https://retrotronics.org/svn/ns32k/) — source of the imported CAD files and PAL documentation (repository revision 168).
- [NetBSD/pc532 FAQ](https://www4.netbsd.org/ports/pc532/faq.html) — historical hardware overview and software information.
- [NetBSD PC532 hardware documentation](https://netbsd.org/docs/Hardware/Machines/PC532/) — historical reference links.
- [NS32K CPU history: PC532](https://www.cpu-ns32k.net/PC532.html) — photographs and original hardware documentation.

Credit for the original motherboard and logic design belongs to George Scolaro
and Dave Rand. The original copyright markings in the drawings are retained.
No new license is asserted for the historical material or the reproduction.
