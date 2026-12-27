---
layout: post
title: "A debugger for my RISC-V CPU: real GDB, over one serial line"
date: 2026-12-27
tags: [riscv, verilog, fpga, ai]
---

[Last time]({% post_url 2026-12-20-risc-v-cpu-memory-rows-lanes %}), my RISC-V core, [**rv-ai-lab**](https://github.com/giuseros/rv-ai-lab), still ignored its own errors: an illegal instruction or a misaligned load just carried on, silently. Now the CPU traps, and on top of traps it got something I didn't expect to have this early: a real debugger. This is GDB on my laptop, stopped inside a bubble sort that runs on the FPGA:

```
$ make gdb PROG=sort
(gdb) break sort
Breakpoint 1 at 0x2df8: file sw/test/sort.c, line 18.
(gdb) continue
42 7 19 3 88 1 56

Breakpoint 1, sort (v=v@entry=0x3e20 <a>, n=n@entry=7) at sw/test/sort.c:18
18	    for (i = 0; i < n - 1; i++)
(gdb) break 23
Breakpoint 2 at 0x2e30: file sw/test/sort.c, line 23.
(gdb) continue

Breakpoint 2, sort (v=v@entry=0x3e20 <a>, n=n@entry=7) at sw/test/sort.c:23
23	                v[j] = v[j + 1];
(gdb) info locals
i = 0
j = 0
tmp = 42
(gdb) print a[j]@2
$3 = {42, 7}
```

It's the standard `gdb-multiarch` from Ubuntu, unmodified. On the board side there's no debug hardware at all. Everything goes through the same serial line that carries `printf`.

## Traps: the CPU stops and says why

A **trap** is the CPU giving up on an instruction and jumping somewhere else. My core traps on:
- an illegal instruction;
- `ecall` and `ebreak`, two instructions that exist only to trap on purpose;
- a misaligned load or store, the case [the last post]({% post_url 2026-12-20-risc-v-cpu-memory-rows-lanes %}) decided to refuse;
- a jump to an address that isn't a multiple of 4.

When it traps, the CPU does four things on the same clock edge:
- it saves the address of the failing instruction in a CSR called `mepc`;
- it saves why in `mcause`;
- it saves the bad value in `mtval` (the address, for a misaligned load);
- it jumps to the address held in `mtvec`.

The trapping instruction itself has no effect: no register written, nothing stored, not counted as retired. A handler can fix things up and come back with `mret`, which jumps to `mepc`.

The C runtime now has a handler for every program. It saves all 32 registers in a block on the stack, calls a C function with a pointer to that block, and on return reloads every register from it. If the program doesn't define its own handler, the default one prints everything it knows:

```
crash: reading a struct at 00001002

trap: load address misaligned (mcause 4) at pc 00000ddc, mtval 00001002
zero 00000000    ra 00000dd0    sp 00007fe0    gp 0000262c
  tp 00000000    t0 000008cc    t1 00007fc4    t2 00000000
...
```

Testing that the registers really are restored had a lesson in it. My first test handler changed a few registers in the saved block and checked that the program saw the new values. A version of the code that forgot to restore one register still passed, because the handler hadn't changed that one. Now the test handler inverts *every* register in the block, including the stack pointer, so any missing restore shows up.

## A debugger is a trap handler

A breakpoint is an `ebreak` instruction written over the instruction you want to stop at. When the CPU reaches it, it traps. If the trap handler can then talk to the laptop, you have a debugger.

GDB already knows how to talk to a small program like that. Its **remote serial protocol** was designed for boards where the debugger runs on a PC and the target runs a small *stub*. The protocol is plain text:
- a packet is `$`, a command, `#` and a two-digit checksum;
- the other side answers `+` (got it) or `-` (send it again).

`m2e30,4` reads 4 bytes at `0x2e30`. `M2e30,4:73001000` writes them. `g` reads every register, `c` continues, and `S05` means "stopped, signal 5" (SIGTRAP: a breakpoint).

My stub lives in the bootloader, because the bootloader is always in memory. It already waits on the serial line for a program to load. Now a `$` arriving instead of a program means GDB is calling, and the bootloader hands over to the stub.

GDB then loads the program itself, with `M` packets, at about 4 KB/s. The stub starts it with `mtvec` pointing at the stub's own trap handler. From then on, every trap in the program, a breakpoint or a crash, lands in the stub:
1. it saves the program's registers in its own memory;
2. it tells GDB why it stopped;
3. it answers GDB's packets until GDB says continue.

The bootloader grew from 1.2 KB to 5.5 KB. That's why RAM went from 16 to 32 KiB and programs now start at `0x2000`.

## Breakpoints for free

I expected breakpoints and single-stepping to be the hard part. They turned out to need nothing beyond reading and writing memory.

Here's what happens when I type `break 23`, then `continue`, in the bubble sort from the session at the top. GDB's debug information says that line 23, `v[j] = v[j + 1]`, starts at address `0x2e30`. The instruction there is `sw a6,0(a3)`: store register `a6`, which holds `v[j+1]`, to the address in `a3`, which is `&v[j]`.

GDB first asks the stub to set a breakpoint there, with a `Z0` packet. My stub answers with an empty packet, which in this protocol means "not supported". So GDB does it itself, like this:

<figure style="margin: 1.5em 0;">
<svg viewBox="0 0 720 612" width="100%" role="img" aria-label="Three columns: GDB on the laptop, the stub in the bootloader, the program from address 0x2000. Each arrow is one packet or one jump, top to bottom. 1, GDB to stub: m2e30,4, read the 4 bytes at 0x2e30. 2, stub to GDB: 23a00601, the instruction there, sw a6,0(a3). 3, GDB to stub: M2e30,4:73001000, write an ebreak over it. 4, GDB to stub: c, continue; the stub jumps back into the program with mret. The program runs the loop and reaches 0x2e30. 5, program to stub: the ebreak traps, the CPU jumps to mtvec, which is the stub. 6, stub to GDB: S05, stopped at a breakpoint. 7, GDB to stub: g, read all registers, pc is 0x2e30. 8, GDB to stub: M2e30,4:23a00601, put the store back. GDB shows: Breakpoint 2, sort.c:23." xmlns="http://www.w3.org/2000/svg" style="font-family: inherit; font-size: 13px;">
<style>
.db-box { fill: var(--bg-card, #fff); stroke: var(--text-muted, #6b7280); stroke-width: 1.2; }
.db-new { fill: var(--accent-soft, #eef0fe); stroke: var(--accent, #4f46e5); stroke-width: 1.4; }
.db-t { fill: var(--text, #1a1d23); }
.db-b { fill: var(--text, #1a1d23); font-weight: 600; }
.db-m { fill: var(--text-muted, #6b7280); font-size: 11.5px; }
.db-mono { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: 12px; }
.db-life { stroke: var(--text-muted, #6b7280); stroke-width: 1; stroke-dasharray: 3 3; }
.db-line { stroke: var(--text-muted, #6b7280); stroke-width: 1.4; fill: none; }
.db-acc { stroke: var(--accent, #4f46e5); stroke-width: 1.8; fill: none; }
.db-head { fill: var(--text-muted, #6b7280); }
.db-ahead { fill: var(--accent, #4f46e5); }
.db-num { fill: var(--text-muted, #6b7280); font-size: 11px; font-weight: 600; }
</style>
<defs>
<marker id="db-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="db-head"/></marker>
<marker id="db-aarrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="db-ahead"/></marker>
</defs>
<!-- lane heads -->
<rect class="db-box" x="40" y="10" width="140" height="40"/>
<text class="db-b" x="110" y="30" text-anchor="middle">GDB</text>
<text class="db-m" x="110" y="44" text-anchor="middle">on the laptop</text>
<rect class="db-box" x="345" y="10" width="150" height="40"/>
<text class="db-b" x="420" y="30" text-anchor="middle">stub</text>
<text class="db-m" x="420" y="44" text-anchor="middle">in the bootloader</text>
<rect class="db-box" x="560" y="10" width="140" height="40"/>
<text class="db-b" x="630" y="30" text-anchor="middle">program</text>
<text class="db-m" x="630" y="44" text-anchor="middle">from 0x2000</text>
<!-- lifelines -->
<line class="db-life" x1="110" y1="50" x2="110" y2="566"/>
<line class="db-life" x1="420" y1="50" x2="420" y2="560"/>
<line class="db-life" x1="630" y1="50" x2="630" y2="560"/>
<!-- 1: read -->
<text class="db-num" x="14" y="109">1</text>
<text class="db-t db-mono" x="265" y="81" text-anchor="middle">m2e30,4</text>
<text class="db-m" x="265" y="96" text-anchor="middle">read the 4 bytes at 0x2e30</text>
<line class="db-line" x1="112" y1="105" x2="416" y2="105" marker-end="url(#db-arrow)"/>
<!-- 2: the answer -->
<text class="db-num" x="14" y="164">2</text>
<text class="db-t db-mono" x="265" y="136" text-anchor="middle">23a00601</text>
<text class="db-m" x="265" y="151" text-anchor="middle">the instruction there: sw a6,0(a3)</text>
<line class="db-line" x1="418" y1="160" x2="114" y2="160" marker-end="url(#db-arrow)"/>
<!-- 3: write ebreak -->
<text class="db-num" x="14" y="219">3</text>
<text class="db-t db-mono" x="265" y="191" text-anchor="middle">M2e30,4:73001000</text>
<text class="db-m" x="265" y="206" text-anchor="middle">write an ebreak over it</text>
<line class="db-acc" x1="112" y1="215" x2="416" y2="215" marker-end="url(#db-aarrow)"/>
<!-- 4: continue, mret -->
<text class="db-num" x="14" y="274">4</text>
<text class="db-t db-mono" x="265" y="246" text-anchor="middle">c</text>
<text class="db-m" x="265" y="261" text-anchor="middle">continue</text>
<line class="db-line" x1="112" y1="270" x2="416" y2="270" marker-end="url(#db-arrow)"/>
<text class="db-t db-mono" x="525" y="246" text-anchor="middle">mret</text>
<text class="db-m" x="525" y="261" text-anchor="middle">back into the program</text>
<line class="db-line" x1="422" y1="270" x2="626" y2="270" marker-end="url(#db-arrow)"/>
<!-- the program runs -->
<rect class="db-new" x="570" y="295" width="120" height="44"/>
<text class="db-m" x="630" y="313" text-anchor="middle">runs the loop …</text>
<text class="db-t" x="630" y="330" text-anchor="middle">reaches <tspan class="db-mono">0x2e30</tspan></text>
<!-- 5: ebreak traps -->
<text class="db-num" x="14" y="384">5</text>
<text class="db-t db-mono" x="525" y="356" text-anchor="middle">ebreak</text>
<text class="db-m" x="525" y="371" text-anchor="middle">traps: jumps to mtvec</text>
<line class="db-acc" x1="628" y1="380" x2="424" y2="380" marker-end="url(#db-aarrow)"/>
<!-- 6: stop reply -->
<text class="db-num" x="14" y="439">6</text>
<text class="db-t db-mono" x="265" y="411" text-anchor="middle">S05</text>
<text class="db-m" x="265" y="426" text-anchor="middle">stopped: a breakpoint (SIGTRAP)</text>
<line class="db-line" x1="418" y1="435" x2="114" y2="435" marker-end="url(#db-arrow)"/>
<!-- 7: registers -->
<text class="db-num" x="14" y="494">7</text>
<text class="db-t db-mono" x="265" y="466" text-anchor="middle">g</text>
<text class="db-m" x="265" y="481" text-anchor="middle">read the registers: pc = 0x2e30</text>
<line class="db-line" x1="112" y1="490" x2="416" y2="490" marker-end="url(#db-arrow)"/>
<!-- 8: put it back -->
<text class="db-num" x="14" y="549">8</text>
<text class="db-t db-mono" x="265" y="521" text-anchor="middle">M2e30,4:23a00601</text>
<text class="db-m" x="265" y="536" text-anchor="middle">put the store back</text>
<line class="db-line" x1="112" y1="545" x2="416" y2="545" marker-end="url(#db-arrow)"/>
<!-- what you see -->
<rect class="db-new" x="16" y="570" width="188" height="32"/>
<text class="db-t db-mono" x="110" y="590" text-anchor="middle">Breakpoint 2, sort.c:23</text>
</svg>
<figcaption style="text-align: center; font-size: .9em; color: var(--text-muted);">Setting a breakpoint and stopping on it. Each arrow is one packet on the serial line (1–4, 6–8) or one jump on the CPU (4, 5), with its meaning under the packet. GDB plants the ebreak itself; the stub only reads and writes memory.</figcaption>
</figure>

The packets carry memory as bytes in address order, and RISC-V is little-endian, so each 4-byte value reads back to front: `23a00601` is the instruction `0x0106a023`, `sw a6,0(a3)`, and `73001000` is `0x00100073`, `ebreak`.

In words:
1. **Steps 1 and 2:** GDB reads the store at `0x2e30` and keeps a copy.
2. **Step 3:** it writes an `ebreak` over it.
3. **Step 4:** it lets the program run.
4. **Step 5:** when the loop gets to line 23, the CPU fetches the `ebreak` instead of the store. It traps before the store happens, and lands in the stub.
5. **Steps 6 to 8:** the stub reports the stop. GDB reads the registers, which is how it knows where the program is, and puts the real store back.

At every stop, GDB puts all the original instructions back, so whatever you look at with `x` or `disassemble` is the real code. On `continue` it plants the breakpoints again.

**Single-stepping works the same way.** GDB decodes the current instruction itself, branches included, works out where execution goes next, plants an `ebreak` there and continues. One source line costs a few dozen packets, which is quick enough at 115200 baud. Even stepping *off* a breakpoint is done like this. GDB removes the breakpoint, plants a temporary one on the next instruction, continues, then puts the first one back.

So the debugger needed no hardware at all. I had planned a single-step bit in the CPU, in case GDB couldn't step on its own. It wasn't needed.

## Where did my printf go?

My first sessions on the board had a problem I should have seen coming: the program's output vanished. This is from GDB's log of the serial line, just after `continue`:

```
r +primes below 1000:\n$S05#b8
```

The program printed `primes below 1000:`, straight onto the same wire as GDB's packets. GDB only reads packets, so it threw the text away and took the `$S05` that followed. Input was worse: a `getchar` would have eaten GDB's own bytes. And when a program ended, nobody told GDB. One session sat there for five minutes, waiting for a stop that never came.

GDB has an answer for this too, called **File-I/O**. The program asks the stub to print, the way a program on Linux asks the kernel: a call number in register `a7`, the arguments in `a0` to `a2`, then `ecall`. I used Linux's numbers: 64 is write, 63 is read, 93 is exit. The `ecall` traps into the stub, and the stub passes the request on to GDB:

```
← Fwrite,1,3e3c,13        write 0x13 bytes from 0x3e3c to stdout
→ m3e3c,13                GDB reads them
← 3432203720313920332038382031203536200a     "42 7 19 3 88 1 56 \n"
→ F13                     done: 0x13 bytes written
```

GDB prints the line in its own terminal and the program carries on. Reading works the same way, with GDB's terminal as the keyboard, and `exit` becomes a `W` packet:

```
1 3 7 19 42 56 88
[Inferior 1 (Remote target) exited with code 01]
```

(GDB prints the code in octal, and it says "exited" even though there's no operating system to exit to. The stub just restarts the bootloader.)

Only programs built for debugging do this. `make gdb` compiles them with a flag that switches `printf`, `getchar` and `exit` over to `ecall`, and with GCC's `-Og` optimisation level. It also buffers output a line at a time, because every request costs a few round trips on the serial line. Normal builds still write straight to the serial port, byte for byte unchanged.

## My first bug hunt

I wanted to drive it myself, so I wrote a small program from scratch, a bubble sort:

```c
void sort(int *v, int n)
{
    int i, j, tmp;
    for (i = 0; i < n - 1; i++)
        for (j = 0; j < n - i - 1; j++)
            if (v[j] > v[j + 1])
            {
                tmp = v[j];
                v[j] = v[j + 1];
                v[j + 1] = tmp;
            }
}
```

I stepped through it with `next` and watched the 42 move to the right one swap at a time with `print a[0]@7`. The first surprise was the stepping order. `next` jumped back and forth between lines 19, 20, 23 and 24, and never stopped on line 22 at all.

The disassembly explained it. A `for` line owns three separate pieces of code: the initialisation, the test and the increment. GCC places the test after the loop body, so the line number keeps going back to the `for`. Line 22 has no code of its own. `tmp = v[j]` merged into line 20's load, because the comparison had already put `v[j]` in a register. The swap is just two stores, lines 23 and 24.

That's `-Og` at work: optimise, but keep the debug information accurate. With full `-O2`, GDB once showed me a loop variable one step behind its real value. With `-O0`, every line would have its own code in source order, but the program would be about a quarter bigger and no longer the code that runs normally.

A crash shows up as a signal, at the right line:

```
Program received signal SIGBUS, Bus error.
sum (p=0x1002) at sw/test/crash.c:17
17	    return p->x + p->y;
(gdb) bt
#0  sum (p=0x1002) at sw/test/crash.c:17
#1  0x00002dcc in main () at sw/test/crash.c:24
```

## Testing a debugger without a debugger

GDB can't be part of the automated tests, because it's an interactive program on the laptop. So the testbench plays GDB. It talks to the simulated board over the simulated serial line, starting with the exact handshake I logged from the real GDB. 324 checks cover:
- every packet the stub handles;
- the error cases: a bad checksum, a malformed packet, a read of an unknown register;
- every kind of trap;
- File-I/O, including partial writes, errors and an end of file.

In one test, the testbench sets every register, then lets a small program invert all 31 of them, and reads them back at the next stop. A stub that forgot to save or restore any single register fails it.

I checked the tests by mutation, as for every part of this project: break the stub in a realistic way and confirm that a test fails. 80 of 82 mutants failed. The other two are equivalent: deleting the code they removed changes nothing today, for example a `gp` reload the bootloader never needs. I kept both as insurance.

## What it can't do yet

**Ctrl-C only works while the program is printing or reading.** To stop a program stuck in a loop, the stub would have to notice a byte arriving while the program runs, and that needs interrupts. My core doesn't have them yet.

**Watchpoints on local variables mostly don't work.** At `-Og` a local variable lives in a register, or nowhere at all, for much of its life, and GDB answers "optimized out".

## What's next

Next is the big one: **pipelining** the core. When the pipelined CPU first runs a program wrong, I'll be able to stop it at the instruction that misbehaves and look, instead of reading waveforms.

The code, tests and all, is on GitHub: [**giuseros/rv-ai-lab**](https://github.com/giuseros/rv-ai-lab).
