# 12-bit SRAM design and verification

A 2 × 6 SRAM array with 6T bit cells in Cadence Virtuoso using gpdk045. The design includes row and column decoders, differential bitlines, precharge and equalization, a write driver, a sense amplifier, and an output latch.

I checked device sizing and address mapping against the schematic, reviewed readbacks for all three data patterns, and independently checked four read/write delay measurements. The nominal Spectre run passed 36 writes and 36 reads at 20 MHz and 1.10 V. Assura reported zero DRC violations and a matching LVS result.

[Spectre netlists, Cadence scripts, and verification results](https://github.com/EvanWeinblatt/cadence-sram)
