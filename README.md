<div align="center">

# Embedded Link Reliability Monitor

**STM32F407 + BeagleBone Black | CRC-8 | Packet-Loss Detection | Live OLED Diagnostics**

![STM32](https://img.shields.io/badge/MCU-STM32F407-blue?style=for-the-badge)
![BeagleBone](https://img.shields.io/badge/Board-BeagleBone%20Black-black?style=for-the-badge)
![Linux](https://img.shields.io/badge/OS-Debian%209%20%28Linux%204.14%29-yellow?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-C%2B%2B11-orange?style=for-the-badge)
![Protocol](https://img.shields.io/badge/Protocol-UART%20115200-green?style=for-the-badge)
![OLED](https://img.shields.io/badge/Display-SSD1306%20I2C-purple?style=for-the-badge)

</div>

---

## Overview

A real-time embedded communication monitoring system where an **STM32F407** transmits CRC-8 protected telemetry over UART, and a **BeagleBone Black** running Embedded Linux receives, validates, and monitors the link reliability. Live diagnostics are shown on an **SSD1306 128x32 OLED** and full packet logs are printed to the terminal.

> **In short:** STM32 sends frames. BeagleBone checks CRC, tracks missing packets, computes reliability, and updates the OLED.

---

## System Architecture

```text
+---------------------------+        UART 115200 8-N-1        +-------------------------------+
|       STM32F407           |  --------------------------->  |       BeagleBone Black        |
|  USART2 (PA2 TX / PA3 RX) |  SEQ,TEMP,STATUS,CRC frames    |  UART1 on /dev/ttyS1          |
|  CubeMX / HAL / Embedded C|                                 |  Debian 9, Linux 4.14.108     |
+---------------------------+                                 +-------------------------------+
                                                                          |
                                                                          | I2C2 (P9_19 SCL, P9_20 SDA)
                                                                          v
                                                              +-------------------------------+
                                                              |   SSD1306 128x32 OLED         |
                                                              |   Live status: S / C / R / Rel|
                                                              +-------------------------------+
**Hardware:**
+--------------------+--------------------------+---------------------------------------------+
|     Component      |           Role           |                 Key Details                 |
+--------------------+--------------------------+---------------------------------------------+
| STM32F407          | Telemetry Transmitter    | ARM Cortex-M4, USART2, PA2 TX, PA3 RX       |
| BeagleBone Black   | Receiver + Monitor       | Debian 9, Linux 4.14.108-ti-r119            |
| SSD1306 OLED       | Live Status Display      | 0.91", 128x32 pixels, I2C address 0x3C      |
| ST-LINK V2         | Firmware Flasher         | SWD interface                               |
| Jumper Wires       | Hardware Interconnect    | UART (3 wires) + I2C (4 wires)              |
+--------------------+--------------------------+---------------------------------------------+

Wiring Connections:
UART: STM32F407 ↔ BeagleBone Black
+-------------------+                 +-------------------+
|    STM32F407      |                 |  BeagleBone Black |
|                   |                 |                   |
|  PA2 (USART2_TX)  |---------------->|  P9_26 (UART1_RX) |
|                   |                 |                   |
|  PA3 (USART2_RX)  |<----------------|  P9_24 (UART1_TX) |
|                   |                 |                   |
|  GND              |-----------------|  P9_1 / P9_2 (GND)|
+-------------------+                 +-------------------+
Important: TX must go to RX. GND is mandatory.


I2C: SSD1306 OLED ↔ BeagleBone Black:
+-------------------+                 +-------------------+
|  SSD1306 OLED     |                 |  BeagleBone Black |
|                   |                 |                   |
|  VCC              |-----------------|  P9_3 / P9_4 (3V3)|
|  GND              |-----------------|  P9_1 / P9_2 (GND)|
|  SDA              |<--------------->|  P9_20 (I2C2_SDA) |
|  SCL              |---------------->|  P9_19 (I2C2_SCL) |
+-------------------+                 +-------------------+

+-----------------------------------------------------------------------------+
| 1. STM32F407 generates telemetry frame every 1 second:                      |
|    Payload: "SEQ:123,TEMP:25.4,STATUS:OK"                                   |
|    Calculates CRC-8 -> Appends ",CRC:6B"                                    |
|    Sends over USART2 at 115200 8-N-1                                        |
+-----------------------------------------------------------------------------+
                                      |
                                      v
+-----------------------------------------------------------------------------+
| 2. BeagleBone Black receives on /dev/ttyS1 (UART1)                          |
|    - Splits payload and CRC field                                           |
|    - Recalculates CRC-8 and compares                                        |
|    - If mismatch -> prints [CRC ERROR] and discards                         |
|    - If match -> parses SEQ, TEMP, STATUS                                   |
+-----------------------------------------------------------------------------+
                                      |
                                      v
+-----------------------------------------------------------------------------+
| 3. Sequence Gap Analysis & Reliability Calculation                          |
|    - If seq > last_seq + 1 -> prints [MISSING] N packet(s)                  |
|    - Reliability = received / (received + missing) * 100                    |
+-----------------------------------------------------------------------------+
                                      |
                     +----------------+----------------+
                     |                                 |
                     v                                 v
+----------------------------------+   +--------------------------------------+
| 4. Terminal Output               |   | 5. SSD1306 OLED Display (128x32)     |
| Full detailed line per packet    |   | Page 0: S:6516  (Sequence)           |
| CRC, Received, Missing, Rel %    |   | Page 1: C:55    (CRC Hex)            |
| Fault logs: [CRC ERROR], etc.    |   | Page 2: R:24    (Received Count)     |
|                                  |   | Page 3: Rel:80% (Reliability)        |
+----------------------------------+   +--------------------------------------+

+-----------------------------------------------------------------------------+
| Full Frame Example:                                                         |
| SEQ:123,TEMP:25.4,STATUS:OK,CRC:6B\r\n                                      |
+-----------------------------------------------------------------------------+


