---
layout: post
title: "My RISC-V CPU measures itself: cycle counters, and a printf at CPI 514"
date: 2026-12-19
tags: [riscv, verilog, fpga, ai]
---

[Last time]({% post_url 2026-11-24-risc-v-cpu-bootloader %}), my RISC-V core, [**rv-ai-lab**](https://github.com/giuseros/rv-ai-lab), got a bootloader, so a new program reaches the board in a second. The next step towards exploring microarchitecture is measurement. A pipeline or a cache is only worth building if I can see what it changes, so the CPU first has to count its own cycles and instructions.

It can now. This is a C program timing pieces of itself, on the FPGA:

```
$ make load PROG=cpi
cpi: the core measures itself
                        iters   cycles   instrs     CPI cyc/iter
empty (the reads)           0        2        2    1.00        2
alu loop                  100      605      604    1.00        6
store loop                100      405      404    1.00        4
load loop                 100      506      406    1.24        5
multiply (libgcc)         100    17920    17918    1.00      179
divide by 7               100    25164    25163    1.00      251
  (a line of 32 characters ...)
print 32 characters        32    69403      135  514.09     2168
```

CPI is cycles per instruction. On a single-cycle core, 1.00 is the best you can get, and anything above it is time spent waiting.

## A second register file

Counters live in **CSRs**, control and status registers. They're a second set of registers, separate from the 32 general ones. There are 4,096 possible addresses, of which a core implements a few dozen. They hold the machine's own state: counters for now, and soon the registers that handle errors.

A normal instruction can't touch a CSR. There are six dedicated instructions, and each one does two things at once: it reads the CSR's old value into a register and writes a new value back. The new value can be a replacement (`csrrw`), the old value with some bits set (`csrrs`) or with some bits cleared (`csrrc`).

So how do you just *read* one? `rdcycle a0` is really `csrrs a0, cycle, x0`: set the bits that are 1 in `x0`. `x0` is always zero, so no bits change and it's a pure read. This matters because `cycle` is read-only, and writing to a read-only CSR is illegal. The spec decides whether an instruction writes from its encoding alone, not from the values in registers. A `csrrs` with source register `x0` doesn't write. A `csrrs` from a register that merely *holds* 0 counts as a write, so on `cycle` it's illegal. The hardware never has to look at the data to decide.

## Two counters, and what "retired" means

There are two counters:
- **`cycle`** counts clock cycles since reset.
- **`instret`** counts instructions *retired*, which means completed.

Both are 64 bits. At 25 MHz a 32-bit counter would wrap in under three minutes, while 64 bits last 23,000 years. RV32 registers are 32 bits wide, so each counter is read as two halves: `cycle` and `cycleh`.

There are actually two names for each counter. `mcycle` is the machine-mode version, which can be written. `cycle` is a read-only copy at another address, which ordinary programs read. In my design they're the same flip-flops behind two addresses.

"Retired" turned out to be the word that needed defining. A load that waits three cycles for slow memory is still one instruction, so it counts once. An illegal instruction does nothing, so it doesn't count at all. That's not pedantry: when I pipeline the core, instructions fetched after a mispredicted branch will be thrown away half-executed. They must not count either. The pipeline will have to produce its own "this one retired" signal, and the counter definition I wrote now is the one it has to meet.

## Testing a counter of time

My tests are architectural: they check what a program computes, never how many cycles it takes. That's the only way the same tests can verify a pipelined or cached core later. A cycle counter, though, is nothing *but* timing.

So the two counters are tested differently:
- **`instret`** is exact: three loads plus a read are 4 instructions, whatever the memory does.
- **`cycle`** only gets properties: at least one cycle per instruction, and not wildly more. The test program computes those itself and leaves 0 or 1 in a register.

The retire log, a line per executed instruction that every future core must reproduce exactly, has the same problem. Any value read from the cycle counter now prints as `(cycles)`.

## A 64-bit read in two halves

Reading a 64-bit counter with 32-bit instructions has a classic trap in it. The low half keeps counting between the two reads, and it can carry into the high half in between:

<figure style="margin: 1.5em 0;">
<svg viewBox="0 0 720 225" width="100%" role="img" aria-label="Five clock cycles of the counter: 5:FFFFFFFE, 5:FFFFFFFF, 6:00000000, 6:00000001, 6:00000002. The low half wraps between the second and third cycle and carries into the high half. A read of the high half in cycle two returns 5; a read of the low half in cycle three returns 00000000. Together they give 5:00000000, 2 to the 32 cycles too small. A second read of the high half in cycle four returns 6, which differs from 5, so the read is retried." xmlns="http://www.w3.org/2000/svg" style="font-family: inherit; font-size: 13px;">
<style>
.ct-box { fill: var(--bg-card, #fff); stroke: var(--text-muted, #6b7280); stroke-width: 1.2; }
.ct-new { fill: var(--accent-soft, #eef0fe); stroke: var(--accent, #4f46e5); stroke-width: 1.4; }
.ct-bad { fill: none; stroke: var(--text-muted, #6b7280); stroke-width: 1.2; stroke-dasharray: 4 3; }
.ct-t { fill: var(--text, #1a1d23); }
.ct-b { fill: var(--text, #1a1d23); font-weight: 600; }
.ct-m { fill: var(--text-muted, #6b7280); font-size: 11.5px; }
.ct-mono { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: 12px; }
.ct-line { stroke: var(--text-muted, #6b7280); stroke-width: 1.4; fill: none; }
.ct-head { fill: var(--text-muted, #6b7280); }
</style>
<defs>
<marker id="ct-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="ct-head"/></marker>
</defs>
<!-- row labels -->
<text class="ct-m" x="10" y="50">counter</text>
<text class="ct-m" x="10" y="118">the read</text>
<!-- counter values, one per cycle -->
<rect class="ct-box" x="90" y="30" width="116" height="32"/>
<text class="ct-t ct-mono" x="148" y="51" text-anchor="middle">5 : FFFFFFFE</text>
<rect class="ct-box" x="216" y="30" width="116" height="32"/>
<text class="ct-t ct-mono" x="274" y="51" text-anchor="middle">5 : FFFFFFFF</text>
<rect class="ct-new" x="342" y="30" width="116" height="32"/>
<text class="ct-t ct-mono" x="400" y="51" text-anchor="middle">6 : 00000000</text>
<rect class="ct-box" x="468" y="30" width="116" height="32"/>
<text class="ct-t ct-mono" x="526" y="51" text-anchor="middle">6 : 00000001</text>
<rect class="ct-box" x="594" y="30" width="116" height="32"/>
<text class="ct-t ct-mono" x="652" y="51" text-anchor="middle">6 : 00000002</text>
<text class="ct-m" x="337" y="22" text-anchor="middle">carry</text>
<!-- the three reads -->
<line class="ct-line" x1="274" y1="64" x2="274" y2="98" marker-end="url(#ct-arrow)"/>
<text class="ct-t ct-mono" x="274" y="116" text-anchor="middle">csrr cycleh</text>
<text class="ct-b" x="274" y="134" text-anchor="middle">→ 5</text>
<line class="ct-line" x1="400" y1="64" x2="400" y2="98" marker-end="url(#ct-arrow)"/>
<text class="ct-t ct-mono" x="400" y="116" text-anchor="middle">csrr cycle</text>
<text class="ct-b" x="400" y="134" text-anchor="middle">→ 00000000</text>
<line class="ct-line" x1="526" y1="64" x2="526" y2="98" marker-end="url(#ct-arrow)"/>
<text class="ct-t ct-mono" x="526" y="116" text-anchor="middle">csrr cycleh</text>
<text class="ct-b" x="526" y="134" text-anchor="middle">→ 6</text>
<!-- outcomes -->
<rect class="ct-bad" x="200" y="160" width="276" height="54"/>
<text class="ct-t" x="338" y="182" text-anchor="middle">high, then low: <tspan class="ct-mono">5 : 00000000</tspan></text>
<text class="ct-m" x="338" y="202" text-anchor="middle">2³² cycles too small</text>
<rect class="ct-new" x="486" y="160" width="224" height="54"/>
<text class="ct-t" x="598" y="182" text-anchor="middle">high again: 6 ≠ 5</text>
<text class="ct-m" x="598" y="202" text-anchor="middle">a carry happened: read again</text>
</svg>
<figcaption style="text-align: center; font-size: .9em; color: var(--text-muted);">Reading a 64-bit counter as two halves. If the carry lands between the reads, the halves don't belong together.</figcaption>
</figure>

The standard fix is in the picture: read the high half, then the low half, then the high half again. If the two highs differ, a carry happened in between, so read again.

The hard part is the test, because the carry window is a few cycles once every 2³² cycles. A test that just reads the counter in a loop would practically never hit it. But the machine-mode counter is writable, so the test sets it to just below a carry, 2³² − *k* cycles, and reads at once. It does that for every *k* from 1 to 64. For one of those *k*, the carry falls exactly between the two reads, whatever the memory latency. A version without the retry then returns a value exactly 2³² off, and the test catches it.

## Telling the compiler what's going on

C can't name a CSR, so the helpers are a line of inline assembly each. The compiler doesn't know what that assembly does. Unless it's told otherwise, it treats the assembly as a calculation with no inputs, which it's free to move or merge.

I tested that by deleting the hints, one at a time:
- **Without `volatile`**, GCC moved the counter read: out of the loop, to before the instruction that set the counter. All 64 test values came out wrong.
- **Without both `volatile` and the `"memory"` clobber**, `rdcycle() - rdcycle()` compiled to the constant 0. GCC decided that two reads of the same thing must give the same answer.

The `"memory"` clobber does one more job: no load or store can move across a counter read, so the code being measured stays between the two reads.

## The numbers

All the loops in the table are measured in exactly the same way, so they can be compared.

**Loads cost an extra cycle; stores don't.** The FPGA's block RAM only answers on a clock edge, so a load waits one cycle for its data. A store just hands its data over. The load loop has one load in its four instructions, hence 5 cycles per iteration, at CPI 1.24.

**A multiply costs about 180 instructions.** My core implements only RV32I, the base instruction set, which has no multiply. So `a * b` is a call into GCC's support library: a loop that shifts and adds once per bit of one operand. My first version of the table had four multiply lines, by 3, 1000, 0x12345 and 0x7FFFFFFF, to show the cost depending on the value. They all cost the same. GCC had passed the *other* operand, the one that changes every iteration, as the one the loop runs over. The M extension, which adds hardware multiply, just moved up my list.

**Printing runs at CPI 514.** At 115200 baud a bit lasts 217 cycles of the 25 MHz clock. A character is 10 bits on the wire, so 2,170 cycles. The CPU can only hand the serial port a new character when the previous one has gone, so it stalls for nearly all of them: the measurement says 2,168.

**The board matches the simulator exactly.** The simulator models the FPGA's clocked RAM, and every line of the table apart from printing has the same cycle count in simulation as on the board. Printing differs only because the simulation runs its serial line much faster, to keep tests quick.

The hardware cost was small: about 540 extra logic elements, mostly the two 64-bit counters. The clock speed didn't change.

## What's next

An illegal instruction still does nothing, silently. So does a misaligned load, or a write through a bad pointer. The next step is **traps**: when something goes wrong, the CPU jumps to a handler that can print where it happened and why. Traps are also what a debugger is built on. A breakpoint is just an instruction that traps on purpose, and a debugger, GDB talking to my board over the serial line, comes next.

The code, tests and all, is on GitHub: [**giuseros/rv-ai-lab**](https://github.com/giuseros/rv-ai-lab).
