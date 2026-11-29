# Matra Alice 32 inside FPGA

Emulation of the **Matra Alice 32** home computer (1984) on a Digilent
**Basys 3** board (AMD Artix-7 XC7A35T). Developer: **D. Laurens**.

## The project

The Alice 32 is a French home computer built around a Motorola **MC6803**
microcontroller and the **Thomson EF9345** semi-graphic display processor.
The machine is entirely described in VHDL and runs on a single FPGA board.

The EF9345 is a VHDL core written for this project: no public VHDL
description of the circuit existed, so it was rebuilt from the Thomson
datasheet and from the behaviour of the original machines. It reproduces the
behaviour of the original chip (AS/DS bus, registers R0 to R7, commands,
character attributes) and produces an **XGA 1024 x 768 at 60 Hz** picture,
which can be shown on any VGA monitor.

Around the processor and the display circuit, the machine has:

* its original ROM and its RAM, in the FPGA internal memory;
* a PS/2 keyboard, translated into the keyboard matrix of the Alice;
* a buzzer for sound;
* a serial link with a PC, which replaces the tape recorder: programs in tape
  format (`.k7`) are sent from the PC with **K7TapeRecorder**.

Today, the Alice starts its MICROCOLOR BASIC and runs the games of the
period, as shown [at the end of this document](#games).

> **ROMs not included.** The Alice system ROMs and the EF9345 character ROMs
> are **not distributed** in this repository. The project cannot be rebuilt
> without them. See [ROMs not included](#roms-not-included) below.

## Documentation

The operation and timing of the EF9345 core are described in detail
(architecture, 130 MHz clocking, XGA timing, VRAM, CPU interface, command
engine, display pipelines, character generator, list of fixes):

* online: https://orpigame.github.io/Alice32-inside-FPGA/ (folder `docs/`);
* as a PDF: [`docs/EF9345 core - operation.pdf`](docs/EF9345%20core%20-%20operation.pdf).

## Repository content

```
Alice32K/
  sources/
    Top_Level.vhd          Top level of the Alice 32
    AddressDecoder.vhd     Memory and I/O address decoding
    ClockGen.VHD           Clock generation (MMCM): 130 MHz for the EF9345
    CPU_Internal_Clock.vhd Processor clock
    RAM_ALICE32K.VHD       System RAM
    define.vhd             Common constants
  CmodA7_Master.xdc        Pin constraints for the Basys 3
  SIMU/Top_level_Tb.vhd    Simulation test bench
  Top_Level_behav.wcfg     Simulation waveform configuration
VHDL core/
  EF9345/                  EF9345 display processor
  MC6800/                  MC6803-compatible microcontroller (CPU, timer,
                           I/O ports, serial interface, internal RAM)
  PS2/                     PS/2 keyboard interface and Alice keyboard matrix
bitstream/
  Alice32.bit              Ready-to-load bitstream for the Basys 3
tools/
  K7TapeRecorder/          Tape loading tool for Windows (K7TapeRecorder.exe)
docs/
  index.html, figures/     EF9345 core documentation (GitHub Pages)
  EF9345 core - operation.pdf
  images/                  Pictures of this presentation
```

## Project history

* **2015: the EF9345 core.** The first files date from March 2015; the video
  memory and the character generator follow in May 2015. The challenge was
  real: no public VHDL description of the EF9345 existed, so the circuit had
  to be rebuilt from the Thomson datasheet and from the behaviour of the
  original machines, while moving from a 625-line television picture to a
  modern VGA monitor.
* **The long pauses.** The project was then set aside several times, for months
  and sometimes years. Each restart meant going back into a design whose
  details had faded with time.
* **Early 2026: the Matra Alice 32.** The Alice 32 is built in January and
  February 2026 around an MC6803, reusing the EF9345 core.
* **November 2026: review and validation.** The core is checked against the
  datasheet and the SGS-Thomson application note, and a series of fixes
  follows: double height, CLF and CLG commands, blinking, memory banks, bus
  timing with the Motorola processor bus, insert output, Busy flag and status
  reading, display of the MAT register. Each fix is validated by dedicated
  test programs run on the machine and by simulation benches of the complete
  core, then checked again with the original Alice software.

## The EF9345 core

* Video output: XGA, 1024 x 768 at 60 Hz (65 MHz pixel clock, 48.36 kHz line
  rate).
* Both EF9345 display modes: 40 x 25 characters (each character cell expanded
  to 24 pixels, 3 x 8) and 80 x 25 characters (12 pixels, 2 x 6). Both
  produce a 960 x 750 active area, which preserves the original aspect ratio.
* Character sets G0, G10, G11, G20 and G21, user-defined G'0, G'10 and G'11
  sets, bichrome and quadrichrome characters, double height and double width,
  underline, blink, conceal, reverse video, hardware cursor.
* Service row, YOR hardware vertical scrolling, PAT/MAT/TGS/DOR/ROR registers,
  insert (overlay) output.
* Commands IND, VSM / VRM, CLF / CLG, KRF / KRG, KRL, OCT, MVB / MVD / MVT,
  INY and NOP. Not implemented: KRC, KRV, KRE, EXP and CMP, not known to be
  used by existing software.
* Simultaneous CPU and video accesses to the VRAM, thanks to dual-port block
  RAMs.

Differences from the original chip: the VRAM is limited to **8 KB** instead
of 16 KB; the core requires a **130 MHz** clock, imposed by the XGA video
pipeline; the video output is VGA-style (separate RGB and active-low H/V sync)
instead of the original television timing.

## Target board: Digilent Basys 3

| Item | Characteristics |
|---|---|
| FPGA | AMD (Xilinx) **Artix-7 XC7A35T-1CPG236C** |
| Resources | 33,280 logic cells, 1,800 Kb of block RAM (50 x 36 Kb BRAM), 90 DSP slices, 5 clock management tiles |
| Board clock | 100 MHz oscillator (pin W5) |
| Internal clocks | 130 MHz for the EF9345 (XGA output), 32 MHz for the processor side, generated by an MMCM |
| Power and programming | Micro-USB port, which also provides the serial link with the PC |
| Development tool | AMD Vivado |

## Connectors used

![Basys 3 board and Alice 32 connections](docs/images/basys3_connections.png)

*Schematic view of the board (not to scale) with the buzzer, the PS/2 module,
the VGA monitor, the PC link and the reset button.*

### Summary

| Connector | Board pin | FPGA pin | Signal | Function |
|---|---|---|---|---|
| Pmod **JA** | JA1 | J1 | `TONE` | Buzzer |
| Pmod **JA** | JA5 or JA11 | — | GND | Buzzer ground |
| Pmod **JC** | JC1 | K17 | `Ps2_Data` | PS/2 keyboard data |
| Pmod **JC** | JC3 | N17 | `Ps2_Clk` | PS/2 keyboard clock |
| Pmod **JC** | JC5 / JC6 | — | GND / VCC 3.3 V | PS/2 module supply |
| **BTNC** push button (centre) | — | U18 | `Reset` | Reset |
| **VGA** | — | see below | `rgb`, `VGA_HSYNC_n`, `VGA_VSYNC_n` | Monitor |
| **Micro-USB** (USB-UART bridge) | — | A18 / B18 | TX / RX | Tape loading from the PC |
| Clock | — | W5 | `Clk` | 100 MHz |

On the Basys 3 Pmod connectors, pins 1 to 6 form one row and pins 7 to 12 the
other; in each row, pin 5 (or 11) is ground and pin 6 (or 12) is 3.3 V.

### Buzzer (Pmod JA)

Sound is output on pin **JA1** (FPGA pin J1), at 3.3 V logic level. The buzzer
is connected between JA1 and a ground pin of the same connector (JA5 or JA11).
The processor drives this signal directly, with bit 7 written to the sound
address. Pins JA2 to JA4 are also connected to bits 0 to 2 of port 2 of the
MC6803.

### PS/2 keyboard (Pmod JC)

The keyboard is connected through a **PS/2 Pmod module** (mini-DIN socket to
I/O pins), plugged into pins **JC1 to JC6**:

| Module pin | Board pin | FPGA pin | Signal |
|---|---|---|---|
| 1 | JC1 | K17 | Data (`Ps2_Data`) |
| 3 | JC3 | N17 | Clock (`Ps2_Clk`) |
| 5 | JC5 | — | Ground |
| 6 | JC6 | — | 3.3 V |

The FPGA internal pull-up resistors are enabled on both lines. The PS/2
keyboard is translated into the keyboard matrix of the Alice.

### Reset

The **centre push button (BTNC, pin U18)** resets the processor and the
keyboard. The other buttons (BTNU, BTND, BTNL and BTNR) are not used.

### VGA output

The VGA connector of the board takes a monitor directly. The picture is
**XGA, 1024 x 768 at 60 Hz** (65 MHz pixel clock, 48.36 kHz line rate,
negative sync pulses).

| Signal | FPGA pins |
|---|---|
| Red (4 bits) | G19, H19, J19, **N19** |
| Green (4 bits) | J17, H17, G17, **D17** |
| Blue (4 bits) | N18, L18, K18, **J18** |
| Horizontal sync | P19 |
| Vertical sync | R19 |

The EF9345 produces only one bit per colour (8 colours): it is carried by the
most significant bit of each component (in bold).

### Serial link (micro-USB)

The micro-USB port of the board includes a USB-UART bridge. The project uses
it to replace the tape recorder: a program in tape format (`.k7`) is sent from
the PC with **K7TapeRecorder**, then loaded with the `CLOAD` or `CLOADM`
command of the Alice.

* Pin A18: transmit (FPGA to PC).
* Pin B18: receive (PC to FPGA).

These two lines are bits 3 and 4 of port 2 of the MC6803 (the
microcontroller's internal serial interface).

## Tape loading software: K7TapeRecorder

**K7TapeRecorder** is a Windows application written by D. Laurens (in Delphi).
The executable is in [`tools/K7TapeRecorder/K7TapeRecorder.exe`](tools/K7TapeRecorder/).
The PC plays the part of the cassette, and the programs travel over the USB
serial link of the board. For the Alice, it reads tapes in **`.K7`** format.
The same tool serves the author's other FPGA emulations; the machine is
chosen with the file type of the open dialog.

### How it works

![K7TapeRecorder window](docs/images/k7taperecorder.png)

*K7TapeRecorder ready to send the Alice tape `crocky_alice.k7` on COM9: one
line per file of the tape, with the information read in its header; each
click on Next file sends the next one.*

The window has three menus: **File**, **Port COM** and **About**.

1. **Port COM**: select the serial port of the board. The menu lists the
   ports present on the PC.
2. **File > Open**: choose a tape file. The tool analyses it, splits it into
   blocks (header block, then data blocks) and lists them in the window.
3. On the Alice, start the load command (`CLOAD` or `CLOADM`).
4. Click **Next file** to send each block. A progress bar follows the
   transfer.
5. **File > Save** does the opposite: it receives a program saved by the
   machine (`CSAVE`) and writes it to a file on the PC.
6. **File > Analyze** shows the content of a tape file without sending it, and
   can split a multi-block tape into separate files.

The transfer is protected by a byte-level handshake: the machine requests
each byte by sending `$AA`, and the tool sends the next byte only when it
receives this request. No byte is lost, whatever the speed of the emulated
machine and of its loading routine.

Serial settings: **115,200 baud, 8 data bits, no parity, 2 stop bits**.

### Serial port setting on the PC: latency timer

The USB-UART bridge of the Basys 3 (FTDI) buffers the received data and only
forwards it to the PC after a delay, the **latency timer**, which is 16 ms by
default. Since K7TapeRecorder waits for the `$AA` request before each byte,
every byte pays this delay, and the transfer becomes very slow.

Set the latency timer to **1 ms**:

1. Open the **Device Manager**, then **Ports (COM & LPT)**.
2. Open the properties of the **USB Serial Port (COMx)** of the board.
3. In **Port Settings**, click **Advanced...**.
4. In **BM Options**, set **Latency Timer (msec)** to **1**, then confirm.

The setting is stored by Windows for this COM port and only has to be done
once.

## ROMs not included

The following files contain copyrighted ROM contents. They are **not
distributed** and are ignored by Git (`.gitignore`). To rebuild the project,
provide them yourself at these locations, with these entities:

| File | Entity | Ports | Content |
|---|---|---|---|
| `Alice32K/sources/ROM_ALICE32K.VHD` | `ROM` | `CLK`, `ADDR[13:0]`, `DO[7:0]` | Alice 32 system ROM (16 KB) |
| `Alice32K/sources/ROM_MONITOR32.VHD` | `ROM_MONITOR` | `CLK`, `ADDR[8:0]`, `DATA[7:0]` | Monitor ROM (512 bytes) |
| `VHDL core/EF9345/ROMCHAR0.VHD` | `ROMCHAR0` | `CLK`, `ADDR[10:0]`, `DO[7:0]` | EF9345 character sets G0 and G10 |
| `VHDL core/EF9345/ROMCHAR1.VHD` | `ROMCHAR1` | `CLK`, `ADDR[8:0]`, `DATA[7:0]` | EF9345 character sets G11 and G20, G10 mask |

All reads are synchronous (one clock cycle of latency). Each EF9345 character
is stored as 10 consecutive bytes, one per scan line.

## Building

1. Create an AMD Vivado project for the part **xc7a35tcpg236-1**.
2. Add all the VHDL files of `Alice32K/sources` and `VHDL core`, plus the four
   ROM files listed above.
3. Add the constraints file `Alice32K/CmodA7_Master.xdc`.
4. Set `Top_Level` as the top module, then generate the bitstream.

The EF9345 core uses the `UNISIM` and `UNIMACRO` libraries
(`BRAM_TDP_MACRO`, `RAM64X2S`).

## Using the bitstream

Load `bitstream/Alice32.bit` with the Vivado Hardware Manager, with the VGA
monitor, the PS/2 keyboard and the buzzer connected as described above. Then
load the programs from the PC with **K7TapeRecorder** (`CLOAD` or `CLOADM`).

## Start-up screen

![Alice 32: start-up screen](docs/images/alice_1_startup.jpg)

*Alice 32 start-up screen: MICROCOLOR BASIC 1.0.*

## Games

![Alice 32: Crocky](docs/images/alice_2_crocky.jpg)

*Crocky (Loriciels, 1984).*

![Alice 32: Fringale](docs/images/alice_3_fringale.jpg)

*Fringale.*

![Alice 32: Galaxion](docs/images/alice_4_galaxion.jpg)

*Galaxion (Loriciels).*

![Alice 32: La Chenille infernale](docs/images/alice_5_la_chenille_infernale.jpg)

*La Chenille infernale (Loriciels).*

## Third-party code

`VHDL core/MC6800/cpu01.vhd` is derived from the 6801 core by John E. Kent
(OpenCores, 2002), distributed under the **GNU General Public License**. Its
header and license notice are kept unchanged.

## License

Copyright D. Laurens, except the third-party code above, which keeps its own
license. See `LICENSE` (CERN-OHL-S v2).

The same EF9345 core drives the **Philips VG5000** emulation:
[VG5000-inside-FPGA](https://github.com/orpigame/VG5000-inside-FPGA). The
other machines of the project are listed in
[FPGA-Emulator](https://github.com/orpigame/FPGA-Emulator).
