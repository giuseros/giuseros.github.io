---
layout: post
title: "Bytes, rows and a clock edge: how my RISC-V CPU's memory works"
date: 2026-12-20
tags: [riscv, verilog, fpga]
---

My RISC-V core, [**rv-ai-lab**](https://github.com/giuseros/rv-ai-lab), is about to get traps: when something goes wrong, the CPU will jump to a handler instead of carrying on. One of the things that should trap is a *misaligned* access, a load or store at an address that doesn't fit the memory's shape. Before I could explain why that's wrong, I had to explain to myself how the memory is actually built. This post is that explanation.

Two numbers describe every memory access here: the address the CPU asks for, and the row the RAM actually reads. They're not the same number.

## The CPU counts bytes, the RAM counts rows

The CPU's addresses count bytes: address `0x100` is byte number 256. The RAM doesn't store bytes one by one, though. It stores 32-bit *rows* of four bytes each, 4,096 of them, which makes 16 KiB.

So the RAM's index is the byte address divided by 4, which in binary just means dropping the low two bits. Those two bits say which of the four bytes in the row you want:

| bytes (CPU address) | row |
|---|---|
| `0x000`–`0x003` | `0x00` |
| `0x004`–`0x007` | `0x01` |
| … | … |
| `0x100`–`0x103` | `0x40` |
| `0x104`–`0x107` | `0x41` |

The CPU uses all of the address; the RAM ignores the low two bits completely. The byte at `0x103` is row `0x40`, position 3.

## Four RAMs side by side

On the FPGA, the RAM is four separate RAMs, each one byte wide, which I call *lanes*. Lane *i* holds byte *i* of every row. All four get the same row number on every access.

<figure style="margin: 1.5em 0;">
<svg viewBox="0 0 720 250" width="100%" role="img" aria-label="The address 0x103 split into its row bits, 0x40, and its lane bits, 3. Below, two rows of the RAM as four byte lanes: row 0x40 holds 44, 33, 22, 11 in lanes 3 to 0, row 0x41 holds 88, 77, 66, 55. For lb from 0x103, all four lanes read row 0x40, and the CPU keeps lane 3, the byte 44." xmlns="http://www.w3.org/2000/svg" style="font-family: inherit; font-size: 13px;">
<style>
.rl-box { fill: var(--bg-card, #fff); stroke: var(--text-muted, #6b7280); stroke-width: 1.2; }
.rl-read { fill: var(--bg-card, #fff); stroke: var(--accent, #4f46e5); stroke-width: 1.4; }
.rl-new { fill: var(--accent-soft, #eef0fe); stroke: var(--accent, #4f46e5); stroke-width: 2; }
.rl-t { fill: var(--text, #1a1d23); }
.rl-b { fill: var(--text, #1a1d23); font-weight: 600; }
.rl-m { fill: var(--text-muted, #6b7280); font-size: 11.5px; }
.rl-mono { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: 12.5px; }
</style>
<!-- the address split -->
<text class="rl-t" x="40" y="34">lb from</text>
<text class="rl-b rl-mono" x="100" y="34">0x103</text>
<text class="rl-t" x="150" y="34">=</text>
<text class="rl-t rl-mono" x="170" y="34">0000 0100 0000</text>
<text class="rl-b rl-mono" x="290" y="34">11</text>
<text class="rl-m" x="227" y="54" text-anchor="middle">bits 13:2 → row 0x40</text>
<text class="rl-m" x="298" y="54" text-anchor="start">bits 1:0 → lane 3</text>
<!-- column headers -->
<text class="rl-m" x="70" y="98" text-anchor="middle">row</text>
<text class="rl-m" x="215" y="98" text-anchor="middle">lane 3</text>
<text class="rl-m" x="315" y="98" text-anchor="middle">lane 2</text>
<text class="rl-m" x="415" y="98" text-anchor="middle">lane 1</text>
<text class="rl-m" x="515" y="98" text-anchor="middle">lane 0</text>
<text class="rl-m" x="640" y="98" text-anchor="middle">bytes</text>
<!-- row 0x40 -->
<text class="rl-t rl-mono" x="70" y="132" text-anchor="middle">0x40</text>
<rect class="rl-new"  x="170" y="110" width="90" height="34"/>
<text class="rl-b rl-mono" x="215" y="132" text-anchor="middle">44</text>
<rect class="rl-read" x="270" y="110" width="90" height="34"/>
<text class="rl-t rl-mono" x="315" y="132" text-anchor="middle">33</text>
<rect class="rl-read" x="370" y="110" width="90" height="34"/>
<text class="rl-t rl-mono" x="415" y="132" text-anchor="middle">22</text>
<rect class="rl-read" x="470" y="110" width="90" height="34"/>
<text class="rl-t rl-mono" x="515" y="132" text-anchor="middle">11</text>
<text class="rl-m rl-mono" x="640" y="132" text-anchor="middle">0x103 … 0x100</text>
<!-- row 0x41 -->
<text class="rl-t rl-mono" x="70" y="176" text-anchor="middle">0x41</text>
<rect class="rl-box" x="170" y="154" width="90" height="34"/>
<text class="rl-t rl-mono" x="215" y="176" text-anchor="middle">88</text>
<rect class="rl-box" x="270" y="154" width="90" height="34"/>
<text class="rl-t rl-mono" x="315" y="176" text-anchor="middle">77</text>
<rect class="rl-box" x="370" y="154" width="90" height="34"/>
<text class="rl-t rl-mono" x="415" y="176" text-anchor="middle">66</text>
<rect class="rl-box" x="470" y="154" width="90" height="34"/>
<text class="rl-t rl-mono" x="515" y="176" text-anchor="middle">55</text>
<text class="rl-m rl-mono" x="640" y="176" text-anchor="middle">0x107 … 0x104</text>
<!-- outcome -->
<text class="rl-t" x="365" y="226" text-anchor="middle">All four lanes read row <tspan class="rl-mono">0x40</tspan>: <tspan class="rl-mono">0x44332211</tspan>. The CPU keeps lane 3: <tspan class="rl-b rl-mono">0x44</tspan>.</text>
</svg>
<figcaption style="text-align: center; font-size: .9em; color: var(--text-muted);">A byte load. Reading a row as one hex number puts lane 3 on the left, which is why the row reads <code>0x44332211</code>.</figcaption>
</figure>

**A load always reads the whole row.** For `lb` (load byte) from `0x103`, all four lanes read row `0x40`, and the RAM hands back `0x44332211`. The RAM doesn't know or care that only one byte was wanted. The CPU uses the low address bits, `11` = 3, to pick byte 3, `0x44`, and sign-extends it into a register. A halfword load picks two lanes, a word load takes all four.

**A store writes only some lanes.** Each lane has its own write enable, and those four bits *are* the byte strobes the CPU sends. For `sb` (store byte) of `0x5A` to `0x103`:
- The CPU copies the byte into every lane: the data is `0x5A5A5A5A`.
- It sets the strobes to `1000`: only lane 3 writes.
- Lane 3 stores `5A` in row `0x40`, and lanes 0 to 2 keep `11`, `22`, `33`. The row becomes `0x5A332211`.

Copying the byte everywhere means the RAM never has to move data between lanes: whichever lane is enabled already has the right byte.

Why four RAMs and not one 32 bits wide? I tried that first. Quartus, the FPGA tool, built a 32-bit RAM with per-byte writes, but silently [dropped its initial contents]({% post_url 2026-11-16-risc-v-cpu-on-an-fpga %}), the program. Four plain one-byte RAMs, each with a single write enable, keep theirs.

## Why the FPGA's RAM reads on a clock edge

So far this would work with any RAM. The part that shapes the CPU is *when* the data comes back.

In simulation, a memory can be just an array: the address changes, and the data at that address is there in the same instant. My first memory was like that, and the simulator still has it, as the ideal reference memory.

The FPGA's RAM blocks don't work that way. The MAX 10 on my board has 182 RAM blocks of 9 Kbit each, and each block captures its address in a register on the clock edge. The data for that address comes out *after* the edge. Quartus's report says it plainly for my four lanes: "Input Registers: yes". They use 16 of the 182 blocks.

Could I skip the blocks and build an instant memory out of ordinary logic? Not at this size. 16 KiB is 131,072 bits, and the whole chip has 49,760 flip-flops. Real memory on this FPGA means block RAM, and block RAM means one clock edge between the address and the data.

## What one clock edge costs

My CPU is single-cycle: each instruction is fetched, decoded, executed and written back within one clock cycle. A RAM that answers one edge later is a problem for that, in two places.

**Fetching instructions: solved for free.** The CPU works out the next instruction's address during the current cycle anyway, because it has to load it into the program counter on the next edge. So it gives that same address to the RAM, and the RAM captures it on the same edge. When the new cycle starts, the next instruction is already there.

**Loads: one cycle of waiting.** A load's address isn't known in advance. It's computed by the load instruction itself, from a register plus an offset, partway through the load's own cycle. Take `lw x5, 0(x10)` (load word) with `x10 = 0x100`:

| | cycle 1 | cycle 2 |
|---|---|---|
| address to the RAM | `0x100`, ready partway through the cycle | `0x100`, held |
| RAM output | the previous read's row | row `0x40`: `0x44332211` |
| CPU | waits: no register write, PC held | writes `x5`, moves on |

The RAM captures row `0x40` on the edge between the two cycles. Without the wait, the CPU would write `x5` at the end of cycle 1, with whatever the previous read left on the RAM's output. So the memory interface tells the CPU "not ready" for one cycle, and the CPU holds everything still. This is the same ready/valid handshake that slow memory or a cache will use later, so a cache won't need any new mechanism in the CPU.

**Stores: free.** A store is written on the edge at the end of its cycle, and nothing has to come back.

This is the extra cycle my [cycle counters]({% post_url 2026-12-19-risc-v-cpu-measures-itself %}) measured: a loop of four instructions, one of them a load, takes 5 cycles per iteration, a CPI of 1.24. A pipeline gets that cycle back. The address goes to the RAM at the end of one pipeline stage, and the data is used in the next, while other instructions keep the rest of the CPU busy. That's one of the reasons the classic five-stage pipeline is shaped the way it is.

Both memories stay in the simulator, the instant one and the clocked one. Every test program runs on both and must give the same results, and the same instruction-by-instruction log. Only the cycle count may differ.

## The access that doesn't fit in a row

Now the misaligned access. A byte always lives in one row, so a byte load or store works at any address. A word at `0x100` fills row `0x40` exactly. But a word at `0x102` is bytes `0x102` to `0x105`: the top half of row `0x40` and the bottom half of row `0x41`.

<figure style="margin: 1.5em 0;">
<svg viewBox="0 0 720 175" width="100%" role="img" aria-label="The same two rows. A word load from 0x102 needs lanes 3 and 2 of row 0x40, bytes 44 and 33, and lanes 1 and 0 of row 0x41, bytes 66 and 55. The correct value is 0x66554433. The RAM reads only row 0x40, so the CPU gets 0x44332211." xmlns="http://www.w3.org/2000/svg" style="font-family: inherit; font-size: 13px;">
<style>
.rm-box { fill: var(--bg-card, #fff); stroke: var(--text-muted, #6b7280); stroke-width: 1.2; }
.rm-new { fill: var(--accent-soft, #eef0fe); stroke: var(--accent, #4f46e5); stroke-width: 2; }
.rm-t { fill: var(--text, #1a1d23); }
.rm-b { fill: var(--text, #1a1d23); font-weight: 600; }
.rm-m { fill: var(--text-muted, #6b7280); font-size: 11.5px; }
.rm-mono { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: 12.5px; }
</style>
<text class="rm-m" x="70" y="22" text-anchor="middle">row</text>
<text class="rm-m" x="215" y="22" text-anchor="middle">lane 3</text>
<text class="rm-m" x="315" y="22" text-anchor="middle">lane 2</text>
<text class="rm-m" x="415" y="22" text-anchor="middle">lane 1</text>
<text class="rm-m" x="515" y="22" text-anchor="middle">lane 0</text>
<!-- row 0x40 -->
<text class="rm-t rm-mono" x="70" y="56" text-anchor="middle">0x40</text>
<rect class="rm-new" x="170" y="34" width="90" height="34"/>
<text class="rm-b rm-mono" x="215" y="56" text-anchor="middle">44</text>
<rect class="rm-new" x="270" y="34" width="90" height="34"/>
<text class="rm-b rm-mono" x="315" y="56" text-anchor="middle">33</text>
<rect class="rm-box" x="370" y="34" width="90" height="34"/>
<text class="rm-t rm-mono" x="415" y="56" text-anchor="middle">22</text>
<rect class="rm-box" x="470" y="34" width="90" height="34"/>
<text class="rm-t rm-mono" x="515" y="56" text-anchor="middle">11</text>
<!-- row 0x41 -->
<text class="rm-t rm-mono" x="70" y="100" text-anchor="middle">0x41</text>
<rect class="rm-box" x="170" y="78" width="90" height="34"/>
<text class="rm-t rm-mono" x="215" y="100" text-anchor="middle">88</text>
<rect class="rm-box" x="270" y="78" width="90" height="34"/>
<text class="rm-t rm-mono" x="315" y="100" text-anchor="middle">77</text>
<rect class="rm-new" x="370" y="78" width="90" height="34"/>
<text class="rm-b rm-mono" x="415" y="100" text-anchor="middle">66</text>
<rect class="rm-new" x="470" y="78" width="90" height="34"/>
<text class="rm-b rm-mono" x="515" y="100" text-anchor="middle">55</text>
<!-- outcomes -->
<text class="rm-m" x="640" y="51" text-anchor="middle">wanted:</text>
<text class="rm-b rm-mono" x="640" y="69" text-anchor="middle">0x66554433</text>
<text class="rm-t" x="365" y="148" text-anchor="middle">lw from <tspan class="rm-mono">0x102</tspan> needs half of each row. One access reads only row <tspan class="rm-mono">0x40</tspan>: <tspan class="rm-mono">0x44332211</tspan>.</text>
</svg>
<figcaption style="text-align: center; font-size: .9em; color: var(--text-muted);">A misaligned word load: four bytes spread over two rows.</figcaption>
</figure>

One access reads one row. Today my CPU sends address `0x102`, the RAM drops the low bits and reads row `0x40`, and the load returns `0x44332211`: two of the right bytes, in the wrong places, and two that aren't part of the word at all. A misaligned store is worse. It writes all of row `0x40`, overwriting two bytes it should never have touched, and never writes row `0x41`. Neither one raises any error.

There are three ways out:
- **Do two accesses**, one per row, and stitch the bytes together. That's two cycles, and a small state machine in the CPU or the bus.
- **Give each lane its own row number.** The four lanes are separate RAMs, so they could read different rows: lanes 3 and 2 row `0x40`, lanes 1 and 0 row `0x41`. Then the bytes get rotated into place. It's one cycle, at the cost of an adder per lane. Some cores do exactly this.
- **Refuse**: treat the access as an error and trap.

RISC-V leaves the choice to the implementation, and I'm going to refuse. A C compiler aligns every `int` and every pointer, so correct code never produces a misaligned access. When one appears, it comes from a bug: a bad cast, or a corrupted pointer. The most useful thing the hardware can do with a bug is report it, with the address. The rule is short: an access traps when its address isn't a multiple of its size. Bytes never trap, halfwords trap at odd addresses, and words trap unless the low two bits are `00`.

That's the next step: **traps**. When something goes wrong (an illegal instruction, a misaligned access, a deliberate breakpoint) the CPU will save where it was and why, and jump to a handler that can print it. Today all of those just carry on, silently.

The code is on GitHub: [**giuseros/rv-ai-lab**](https://github.com/giuseros/rv-ai-lab).
