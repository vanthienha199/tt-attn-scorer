# Attention Scorer, a Tiny Tapeout tile

This is a small chip design that stores one list of 8 numbers, compares it with up to 64 other lists, and reports which one matches best and with what score.

![3D render of the Attention Scorer layout](docs/hero.jpg)

*A 3D render of the submitted layout, coloured by layer, with the oxide hidden. The colours are chosen for the picture. They are not the colours of a real chip.*

**Status:** submitted to the [Tiny Tapeout SKY 26d](https://tinytapeout.com/chips/ttsky26d/tt_um_hale_attn_scorer) shuttle on Nov 10 2026 and [merged](https://github.com/TinyTapeout/tinytapeout-sky-26d/pull/303) on Nov 12. The run closed on Nov 30. Chips are expected in May 2027. I did not order a board, so no chip will come to me.

## The story

AI models wrote the TL-Verilog design. The checks said it was correct, and it was wrong.

The chip must ignore every key after the 64th. The first version that passed also scored a 65th key. My first test set could not show this, because its late keys could never win. A [second test set](https://github.com/vanthienha199/attention-tile/blob/main/tb/gen_vectors_extra.py) sent a 65th key that would win, and it caught the bug.

The models never judged their own work. A [plain program](https://github.com/vanthienha199/attention-tile/blob/main/scripts/check.sh) did that. The version in this repository is the repaired one. The [wrong version](https://github.com/vanthienha199/attention-tile/blob/main/agentflow/design_v1_64key_bug.tlv) is kept in the design study.

## What it does

- The stored list (the query) has 8 signed 8-bit numbers. Each other list (a key) has the same shape.
- The score is a dot product: multiply the numbers pair by pair and add the results. It has 16 bits and stops at the limit instead of wrapping.
- One multiplier is shared. One key byte goes in per clock, so a key takes 8 clocks.
- If two keys tie, the earlier one stays. The result is read as 3 bytes: the index, the high byte of the score, the low byte of the score.

Language models do this kind of scoring in their attention step. This chip does only that small part.

| | |
|---|---|
| Size | one tile, 161.0 x 111.52 micrometres |
| Process | SkyWater 130 nm |
| Logic | 1,075 standard cells after synthesis, 126 of them flip-flops |
| Declared clock | 40 MHz, a target from timing analysis |

## What was checked, and how

- **Simulation.** Every output byte is compared with a Python reference model over 7,968 cycles from two test sets (3,410 + 4,558). The repaired version has 0 mismatches. The same test passes on the Verilog code and on the gate-level netlist.
- **Layout.** The build of the submitted commit, `cc0e5ee`, passed all 4 jobs: [layout, precheck, gate-level test and viewer](https://github.com/vanthienha199/tt-attn-scorer/actions/runs/36620630812). Routing, Magic DRC, LVS and antenna checks report 0 errors.
- **Short formal proof.** For any input, the design and a separate reference design give the same outputs for the first 15 cycles after reset. The [proof setup](https://github.com/vanthienha199/attention-tile/tree/main/formal) is in the design study.

## What was not done

- It is not a transformer, a language model or an accelerator. There is no softmax and no weighted sum.
- It has been tested in simulation only. The chips are not made yet, and it was never run on an FPGA.
- There is no measured speed or power. The layout was built against a 50 MHz constraint and misses it in the slow corner. The declared clock is 40 MHz.
- The formal proof does not cover all time. Loading a query and one key already takes 16 cycles, which is longer than the 15 cycles it covers.
- The [datasheet](docs/info.md) has one inaccurate sentence. It says that any other command discards a partial key. IDLE and LOAD_Q do. READ does not: the partial key stays, and the next key byte continues it.

## Look at it or run it again

- Open the layout in the [3D viewer](https://vanthienha199.github.io/tt-attn-scorer/).
- Read the design in [`tlv/scorer.tlv`](tlv/scorer.tlv). SandPiper generated [`src/project.v`](src/project.v) from it.
- Read the pin protocol in [`docs/info.md`](docs/info.md).
- Run the simulation test with Python and Icarus Verilog installed:

```sh
cd test
pip install -r requirements.txt
make -B
```

## The other repository

This repository holds the design that was submitted. [attention-tile](https://github.com/vanthienha199/attention-tile) holds the study behind it: the spec, the checker, the attempts and the first version that was wrong.

## Credits

- [TL-Verilog](https://www.redwoodeda.com/tl-verilog) is the design language. [SandPiper](https://gitlab.com/rweda/sandpiper-saas), from Redwood EDA, turns it into Verilog. [Makerchip](https://makerchip.com) is the browser editor for TL-Verilog.
- [Tiny Tapeout](https://tinytapeout.com) provides the shuttle, the project template and the build flow.
- The [SkyWater 130 nm open PDK](https://github.com/google/skywater-pdk) describes the process. [LibreLane](https://github.com/librelane/librelane) built the layout.
- AI models wrote the TL-Verilog design file: DeepSeek first, and Claude when it got stuck.

This is a personal project. Being named here does not mean that anyone endorses it.

## Licence

Apache 2.0. See [LICENSE](LICENSE).
