# XOR Gate on Arduino Uno with OpenPLC

A ladder logic (IEC 61131-3) XOR gate built in **OpenPLC Editor** and running on an **Arduino Uno R3** used as a PLC.
The output turns **ON when exactly one of the two inputs is ON**, and OFF when both are OFF or both are ON.

All four input combinations were tested on the real board using the OpenPLC Editor live debugger (screenshots below).

\---

## Table of contents

* [How it works](#how-it-works)
* [Hardware](#hardware)
* [I/O map](#io-map)
* [Wiring](#wiring)
* [Ladder logic](#ladder-logic)
* [Truth table](#truth-table)
* [Test results (live debugger)](#test-results-live-debugger)
* [Build and upload](#build-and-upload)
* [Troubleshooting / lessons learned](#troubleshooting--lessons-learned)
* [Repository structure](#repository-structure)
* [Possible extensions](#possible-extensions)
* [Safety notes](#safety-notes)
* [License](#license)

\---

## How it works

The rung has two parallel paths that join only at the output coil:

|Path|Condition|Meaning|
|-|-|-|
|Top|`A AND NOT B`|A is ON, B is OFF|
|Bottom|`NOT A AND B`|A is OFF, B is ON|

If either path conducts, `Motor` is energised:

```
Motor = (A AND NOT B) OR (NOT A AND B) = A XOR B
```

Equivalent Structured Text (what the editor generates from the ladder):

```iecst
Motor := (A AND NOT B) OR (NOT A AND B);
```

\---

## Hardware

|Item|Qty|Notes|
|-|-|-|
|Arduino Uno R3 (ATmega328P)|1|Genuine or compatible clone|
|USB-B cable|1|Must be a data cable, not charge-only|
|Push buttons or switches|2|Normally open (NO)|
|10 kΩ resistors|2|Pull-down resistors for the inputs|
|Breadboard and jumper wires|–||
|Relay module (optional)|1|To switch a real load instead of the on-board LED|

**Software tested with:**

* OpenPLC Editor v4 (STruC++ 0.8.1, Arduino CLI 1.4.1)
* Windows, Arduino Uno on `COM3`

\---

## I/O map

|Variable|Class|Type|Location|Uno pin|Function|
|-|-|-|-|-|-|
|`A`|Local|BOOL|`%IX0.0`|D2|Input A (switch/button)|
|`B`|Local|BOOL|`%IX0.1`|D3|Input B (switch/button)|
|`Motor`|Local|BOOL|`%QX0.0`|D13|Output (on-board **L** LED)|

Variables table in OpenPLC Editor:

!\[Variables table](docs/images/variables-table.png)

Pin mapping (**Device → Configuration → Pin Mapping**):

!\[Pin mapping](docs/images/pin-mapping.png)

> In this project, pin mapping is defined explicitly in the editor: `%QX0.0` drives \\\*\\\*D13\\\*\\\* (on-board LED).

\---

## Wiring

```
INPUT A:  5V ──\\\[switch / button]──┬── D2
                                  └──\\\[10 kΩ]── GND

INPUT B:  5V ──\\\[switch / button]──┬── D3
                                  └──\\\[10 kΩ]── GND

OUTPUT:   D13 → on-board "L" LED (no wiring needed)
          optional: D13 → relay module IN, 5V → VCC, GND → GND
```

The 10 kΩ pull-down resistors hold each input at 0 V when the switch is open, so the inputs never float.

**Quick test without buttons:** connect D2 and D3 to GND with jumper wires. To set an input to `1`, move its wire from GND to 5V.

\---

## Ladder logic

```
        A            B                                 Motor
 |─────] \\\[──────────]/\\\[─────┬───────────────────────────( )─────|
 |                          |
 |      A            B      |
 |─────]/\\\[──────────] \\\[─────┘
```

* `] \\\[` = normally open contact (passes power when the variable is TRUE)
* `]/\\\[` = normally closed contact (passes power when the variable is FALSE)
* `( )` = output coil

\---

## Truth table

|A (D2)|B (D3)|Motor (D13 / L LED)|
|:-:|:-:|:-:|
|0|0|**OFF**|
|1|0|**ON**|
|0|1|**ON**|
|1|1|**OFF**|

\---

## Test results (live debugger)

Screenshots from the OpenPLC Editor debugger connected to the Arduino Uno.
Green wires show power flow; highlighted contacts show which variables are TRUE.

|A = 0, B = 0 → Motor **OFF**|A = 1, B = 0 → Motor **ON**|
|:-:|:-:|
|<img src="docs/images/state-A0-B0.png" width="420" alt="A=0 B=0">|<img src="docs/images/state-A1-B0.png" width="420" alt="A=1 B=0">|
|**A = 0, B = 1 → Motor ON**|**A = 1, B = 1 → Motor OFF**|
|<img src="docs/images/state-A0-B1.png" width="420" alt="A=0 B=1">|<img src="docs/images/state-A1-B1.png" width="420" alt="A=1 B=1">|

All four states match the truth table. ✅

\---

## Build and upload

1. Open the project folder in **OpenPLC Editor**.
2. **Device → Configuration**

   * Device: **Arduino Uno**
   * Communication Port: the Uno's COM port (e.g. `COM3`)
3. Check the **Pin Mapping** table matches the [I/O map](#io-map).
4. Close any other program using the COM port (Arduino IDE, Serial Monitor, Modbus tools).
5. Click **Build** to compile and upload the program to the Uno.
6. Click **Connect**, then start the **debugger** to watch the rung live.
7. Change the inputs and compare the L LED with the [truth table](#truth-table).

\---

## Troubleshooting / lessons learned

|Problem|Cause|Fix|
|-|-|-|
|`Undeclared variable 'X'`|Name used in the ladder is not in the variables table|Add the variable (Class **Local**, Type **BOOL**) with the same name|
|`Expected END\\\_PROGRAM, found %QX0.0`|Raw addresses (`%IX0.0`) typed on contacts/coils|Put addresses in the **Location** column; use **names** in the ladder|
|Location column cannot be set|Class set to `Input` / `Output`|Set Class to **Local**, then enter the Location|
|Output is always ON|A vertical link between the first and second contact columns turned the rung into `(A OR NOT A) AND (B OR NOT B)`|Keep the two paths separate until they join at the coil (see [Ladder logic](#ladder-logic))|
|`No OpenPLC firmware answered` on Connect|The board is running a normal Arduino sketch, or nothing has been uploaded yet|Build/upload from OpenPLC first, then Connect|
|Port busy / upload fails|Another program has the COM port open|Close Arduino IDE, Serial Monitor, QModMaster, etc.|
|Inputs flicker randomly|Floating input pins|Add 10 kΩ pull-down resistors, or keep jumper wires on GND when not "pressed"|

\---

## Repository structure

```
.
├── README.md               ← this file
├── .gitignore              ← excludes build output
├── docs/
│   └── images/             ← screenshots used in this README
└── XORgate/                ← OpenPLC Editor project folder
```

> Copy your OpenPLC project folder (`XORgate/`) into the repository. The `build/` folder inside it is generated on every build and is excluded by `.gitignore`.

\---

## Possible extensions

* Drive a **relay module** from the output to switch a real lamp or contactor.
* Add a **start/stop latch** (seal-in) circuit as a second rung.
* Enable a **Modbus RTU server** in OpenPLC and monitor the I/O from a PC (QModMaster) or an HMI (e.g. FUXA).
* Add timers (`TON`) or counters (`CTU`) from the standard function block library.

\---

## Safety notes

* Arduino I/O pins are **5 V, max \~20 mA**. Never connect 24 V industrial signals directly.
* Do not drive motors or other loads directly from a pin. Use a relay or transistor module.
* If you switch mains voltage with a relay, use an enclosed module and keep the circuit unpowered while wiring.
* An Arduino is **not** a safety-rated controller. Do not use this for emergency stops or safety-critical machines.

\---

