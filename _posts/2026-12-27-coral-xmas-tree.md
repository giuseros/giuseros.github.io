---
layout: post
title: "A Christmas tree that lights up when it sees you"
date: 2026-12-27 22:00:00
tags: [coral, edge-ai, tpu, ai]
---

I've had a Google Coral Dev Board in a drawer for a while: a small Linux board with an **Edge TPU**, Google's chip for running neural networks. I also had a [Pi Hut 3D RGB Xmas Tree](https://thepihut.com/products/3d-rgb-xmas-tree-for-raspberry-pi), a little circuit-board tree with 25 RGB LEDs that's meant to plug onto a Raspberry Pi. Over the Christmas break I put the two together, with Claude as my lab partner. Now the TPU watches a webcam, and when it sees a person, the tree fades from a warm glow into a red, green and gold twinkle.

## Seeing people

The detector is SSD MobileNet v2, trained on the COCO dataset and compiled for the Edge TPU. It reads a USB webcam, finds the people in each frame and draws a box around each one. On the TPU one frame takes about **15 ms**, so the tree reacts almost as soon as someone walks in.

## The tree doesn't fit

The tree uses only four pins of the Pi's 40-pin header: 5V, ground, and two GPIOs (pins 22 and 32), which Pi Hut's code toggles to send the LEDs their colours. The Coral has a Pi-compatible header, so I expected the tree to plug straight on. It doesn't: on the Coral, pin 32 is a PWM output.

The LEDs are **APA102s**, which take a clock line and a data line. That is exactly SPI, and the Coral has a hardware SPI port on the same header. So the tree is wired to the Coral's SPI pins with four jumper wires:

<figure style="margin: 1.5em 0;">
<svg viewBox="0 0 720 250" width="100%" role="img" aria-label="Wiring between the Coral Dev Board's 40-pin header and the Xmas tree's socket. Coral pin 2, 5V, goes to tree pin 2. Coral pin 6, ground, goes to tree pin 6. Coral pin 19, SPI1 MOSI, goes to tree pin 32, the LEDs' data. Coral pin 23, SPI1 SCLK, goes to tree pin 22, the LEDs' clock." xmlns="http://www.w3.org/2000/svg" style="font-family: inherit; font-size: 13px;">
<style>
.xt-box { fill: var(--bg-subtle, #f7f8fa); stroke: var(--text-muted, #6b7280); stroke-width: 1.2; }
.xt-tpu { fill: var(--accent-soft, #eef0fe); stroke: var(--accent, #4f46e5); stroke-width: 1.4; }
.xt-pin { fill: var(--bg-card, #fff); stroke: var(--text-muted, #6b7280); stroke-width: 1.4; }
.xt-t { fill: var(--text, #1a1d23); }
.xt-b { fill: var(--text, #1a1d23); font-weight: 600; }
.xt-m { fill: var(--text-muted, #6b7280); font-size: 11.5px; }
.xt-a { fill: var(--accent, #4f46e5); font-size: 11.5px; font-weight: 600; }
.xt-mono { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: 12px; }
.xt-line { stroke: var(--text-muted, #6b7280); stroke-width: 1.6; fill: none; }
.xt-sig { stroke: var(--accent, #4f46e5); stroke-width: 1.8; fill: none; }
</style>
<!-- Coral -->
<rect class="xt-tpu" x="20" y="20" width="250" height="210" rx="8"/>
<text class="xt-b" x="40" y="46">Coral Dev Board</text>
<text class="xt-m" x="40" y="63">40-pin header</text>
<text class="xt-t xt-mono" x="40" y="99">pin 2</text><text class="xt-m" x="110" y="99">5V</text>
<text class="xt-t xt-mono" x="40" y="139">pin 6</text><text class="xt-m" x="110" y="139">GND</text>
<text class="xt-t xt-mono" x="40" y="179">pin 19</text><text class="xt-m" x="110" y="179">SPI1 MOSI</text>
<text class="xt-t xt-mono" x="40" y="219">pin 23</text><text class="xt-m" x="110" y="219">SPI1 SCLK</text>
<circle class="xt-pin" cx="262" cy="95" r="5"/>
<circle class="xt-pin" cx="262" cy="135" r="5"/>
<circle class="xt-pin" cx="262" cy="175" r="5"/>
<circle class="xt-pin" cx="262" cy="215" r="5"/>
<!-- tree -->
<rect class="xt-box" x="450" y="20" width="250" height="210" rx="8"/>
<text class="xt-b" x="470" y="46">Xmas tree</text>
<text class="xt-m" x="470" y="63">socket, Raspberry Pi numbering</text>
<text class="xt-t xt-mono" x="485" y="99">pin 2</text><text class="xt-m" x="555" y="99">5V</text>
<text class="xt-t xt-mono" x="485" y="139">pin 6</text><text class="xt-m" x="555" y="139">GND</text>
<text class="xt-t xt-mono" x="485" y="179">pin 32</text><text class="xt-m" x="555" y="179">LED data</text>
<text class="xt-t xt-mono" x="485" y="219">pin 22</text><text class="xt-m" x="555" y="219">LED clock</text>
<circle class="xt-pin" cx="463" cy="95" r="5"/>
<circle class="xt-pin" cx="463" cy="135" r="5"/>
<circle class="xt-pin" cx="463" cy="175" r="5"/>
<circle class="xt-pin" cx="463" cy="215" r="5"/>
<!-- wires -->
<line class="xt-line" x1="267" y1="95" x2="458" y2="95"/>
<line class="xt-line" x1="267" y1="135" x2="458" y2="135"/>
<line class="xt-sig" x1="267" y1="175" x2="458" y2="175"/>
<line class="xt-sig" x1="267" y1="215" x2="458" y2="215"/>
<text class="xt-a" x="362" y="168" text-anchor="middle">data</text>
<text class="xt-a" x="362" y="208" text-anchor="middle">clock</text>
<text class="xt-m" x="362" y="88" text-anchor="middle">power</text>
<text class="xt-m" x="362" y="128" text-anchor="middle">ground</text>
</svg>
<figcaption style="text-align: center; font-size: .9em; color: var(--text-muted);">Four jumper wires. Power and ground are on the same pins on both boards; the two LED lines move to the Coral's hardware SPI.</figcaption>
</figure>

The driver needs no library. Linux exposes the SPI port as a file, `/dev/spidev0.0`, and APA102s speak a simple format: four zero bytes, then four bytes per LED (a brightness, then blue, green, red), then a few more zero bytes. Writing that buffer to the file is one `os.write`.

**Finding pin 1 was the hard part.** The tree has no pin numbers printed on it, and its socket is a full 2×20, so every hole looks the same. I found the pins by looking for copper tracks instead: only three sockets in one row have them, the 1st, 11th and 16th from one end. That fits pins 2, 22 and 32 if counting starts at the 5V end. Ground has no track of its own: it reaches the tree through the copper plane, so pin 6 only shows the little spokes that connect it to the plane.

The first test lit nothing. The Coral side looked fine: the kernel had the SPI port up, and the bytes were going out. I had clock and data swapped. Once I swapped them back, the tree went white, red, green and blue in turn, and then a dot chased round it. The star on top is LED 0.

## Patterns and a web page

The tree has two **slots**: one pattern plays while a person is in view, the other the rest of the time, and they cross-fade over one second. The web page that shows the camera now has three rows of buttons: one row for each slot, both picking from the same seven patterns (warm glow, twinkle, rainbow, candy cane, snow, fire, off), and a third for how long the "someone's here" pattern stays after the last detection, from 1 second to 5 minutes. The choices are saved on the board, so they survive a restart. My favourite for "someone's here" is Fire.

Two details make it behave like a decoration rather than a demo:
- **Detection runs all the time**, in a background thread, so the tree reacts with no browser open. The web page only shows the latest annotated frame.
- **The animation has its own thread**, at 30 frames a second. The detector just records "I saw someone at time *t*", and the animation decides what that means. If the detector misses a person for a frame or two, the tree doesn't flicker.

## It gets hot

After a while the heatsink was too hot to touch, so I checked: the CPU was at 60 °C and the TPU at 56 °C, with the fan still off. It only switches on at 65 °C, and the board starts throttling at 75 °C, so this is normal. The TPU runs the network in 15 ms a frame, but the app around it keeps one of the four CPU cores about 87% busy.

## What's next

Starting the app at boot, so the tree works as soon as it's plugged in. For now it runs from a terminal.

The code is on GitHub: [**giuseros/coral-tpu**](https://github.com/giuseros/coral-tpu), in `xmas_tree/`.
