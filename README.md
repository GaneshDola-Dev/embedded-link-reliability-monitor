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

```mermaid
flowchart LR
    A["STM32F407\nUSART2 115200\nTX: PA2 / RX: PA3"] -->|"UART 8-N-1\nSEQ,TEMP,STATUS,CRC"| B["BeagleBone Black\nUART1 /dev/ttyS1\nC++11 Monitor"]
    B -->|"I2C2\nP9_19 SCL / P9_20 SDA"| C["SSD1306 OLED\n128x32\nLive Status"]
    B -->|"Terminal"| D["Detailed Log\nCRC / MISSING / Reliability"]

---------------------------------------------------------------------------------------------------------------------------------------------------------------------
Hardware
Component	Role	Key Details
STM32F407	Telemetry transmitter	ARM Cortex-M4, USART2, PA2 TX, PA3 RX
BeagleBone Black	Receiver + monitor	Debian 9, Linux 4.14.108-ti-r119
SSD1306 OLED	Live dashboard	0.91", 128x32, I2C 0x3C
ST-LINK V2	Firmware flashing	SWD
Jumper Wires	Interconnect	UART (3 wires) + I2C (4 wires)
    
