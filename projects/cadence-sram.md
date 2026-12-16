# 12-bit SRAM design and verification

University of Florida VLSI Circuits and Technology team project. We implemented a 2 × 6 SRAM array with 6T bit cells in Cadence Virtuoso using gpdk045. The design includes row and column decoders, differential bitlines, precharge and equalization, a write driver, a sense amplifier, and an output latch.

I checked 6T device sizing and address mapping against the schematic, reviewed the readbacks for all three data patterns, and independently checked four read/write timing measurements. My teammate reviewed the layout and reran physical verification.

| Check | Result |
| --- | --- |
| Nominal Spectre schematic simulation | 36 writes and 36 reads passed at 20 MHz and 1.10 V. |
| Invalid addresses | All four cases inhibited both wordline selection and writes. |
| Sampled access delays | 0.15 ns writes and 0.24–0.25 ns reads at the nominal schematic operating point. |
| Assura physical verification | Zero DRC violations and a matching LVS result. |

AI-assisted scripts generated the Cadence views and testbench. The timing figures are from nominal schematic simulation.
