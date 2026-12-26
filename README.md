<div align="center">

# Embedded Linux Reliability Monitor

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

A real-time embedded communication monitoring system where an **STM32F407** transmits CRC-8 protected telemetry over UART, and a **BeagleBone Black** running Embedded Linux receives, validates, and monitors link reliability. Live diagnostics are shown on an **SSD1306 128×32 OLED** and full packet logs are printed to the terminal.

> **In short:** STM32 sends frames. BeagleBone checks CRC, tracks missing packets, computes reliability, and updates the OLED.

---

## System Architecture

| Sender | Link | Receiver | Peripherals |
| :--- | :--- | :--- | :--- |
| **STM32F407** (USART2, PA2 TX / PA3 RX) | UART 115200 8-N-1 | **BeagleBone Black** (UART1 on `/dev/ttyS1`) | I2C2 → SSD1306 OLED + Terminal |


---

## Hardware Components

| Component | Role | Key Details |
| :--- | :--- | :--- |
| STM32F407 | Telemetry Transmitter | ARM Cortex-M4, USART2, PA2 (TX), PA3 (RX) |
| BeagleBone Black | Receiver + Monitor | Debian 9, Linux 4.14.108-ti-r119 |
| SSD1306 OLED | Live Status Display | 0.91", 128×32 pixels, I2C address `0x3C` |
| ST-LINK V2 | Firmware Flasher | SWD interface |
| Jumper Wires | Hardware Interconnect | UART (3 wires) + I2C (4 wires) |

---

## Wiring Connections

### UART: STM32F407 ↔ BeagleBone Black

| STM32F407 Pin | Signal | BeagleBone Pin | Signal |
| :---: | :---: | :---: | :---: |
| **PA2** | `USART2_TX` | **P9_26** | `UART1_RX` |
| **PA3** | `USART2_RX` | **P9_24** | `UART1_TX` |
| **GND** | Ground | **P9_1 / P9_2** | Ground |

> **Rule:** TX of one board must connect to RX of the other board. Common GND is mandatory.

### I2C: SSD1306 OLED ↔ BeagleBone Black

| OLED Pin | BeagleBone Pin | Function |
| :---: | :---: | :--- |
| **VCC** | `P9_3` or `P9_4` | 3.3V Power |
| **GND** | `P9_1` or `P9_2` | Ground |
| **SDA** | **P9_20** | I2C2 Data |
| **SCL** | **P9_19** | I2C2 Clock |

---

## How It Works
[1. STM32F407 Transmit]
│ Payload: "SEQ:123,TEMP:25.4,STATUS:OK"
│ CRC-8 calculated -> Appends ",CRC:6B"
▼
[2. UART1 Reception on BeagleBone]
│ Reads /dev/ttyS1 line by line
│ Splits payload and CRC field
▼
[3. CRC-8 Validation]
├── Mismatch ──> Prints "[CRC ERROR]" and discards frame
└── Match ─────> Parses SEQ, TEMP, STATUS
▼
[4. Sequence Gap Analysis]
│ If seq > last_seq + 1 -> Prints "[MISSING] N packet(s)"
│ Reliability = received / (received + missing) * 100
▼
[5. Dual Output]
├── Terminal: Full detailed packet log + error alerts
└── OLED: Page 0 S:seq | Page 1 C:crc | Page 2 R:count | Page 3 Rel:%


---

## Frame Format

| Field | Example | Size | Description |
| :--- | :--- | :---: | :--- |
| SEQ | `123` | 1–5 bytes | Sequence number, increments every second |
| TEMP | `25.4` | 4 bytes | Simulated temperature |
| STATUS | `OK` | 2 bytes | Controller status |
| CRC | `6B` | 2 bytes | CRC-8 checksum (hex) over payload |

---

## ⚙️ STM32F407 Firmware

### STM32CubeMX Configuration

USART2 is configured for asynchronous UART communication.

| Parameter | Configuration |
|-----------|---------------|
| Peripheral | USART2 |
| Mode | Asynchronous |
| Baud Rate | 115200 |
| Word Length | 8 Bits |
| Parity | None |
| Stop Bits | 1 |
| Hardware Flow Control | None |
| TX Pin | PA2 |
| RX Pin | PA3 |

### CRC-8 Implementation

The firmware implements CRC-8 to detect data corruption during UART transmission.

**CRC Configuration**

- Polynomial: `0x07`
- Initial Value: `0x00`
- CRC Width: 8 bits
- Input Reflection: Disabled
- Output Reflection: Disabled
- Final XOR: `0x00`

**CRC-8 Function**

~~~c
static uint8_t crc8(const uint8_t *data, size_t len)
{
    uint8_t crc = 0;

    for (size_t i = 0; i < len; i++)
    {
        crc ^= data[i];

        for (int j = 0; j < 8; j++)
        {
            if (crc & 0x80)
                crc = (uint8_t)((crc << 1) ^ 0x07);
            else
                crc <<= 1;
        }
    }

    return crc;
}
~~~

### UART Data Transmission

The STM32F407 transmits a telemetry packet approximately every second.

~~~c
char payload[48];
char tx_buffer[64];

sequence++;

int payload_len = snprintf(
    payload,
    sizeof(payload),
    "SEQ:%lu,TEMP:25.4,STATUS:OK",
    (unsigned long)sequence
);

if (payload_len > 0 && payload_len < (int)sizeof(payload))
{
    uint8_t crc = crc8(
        (const uint8_t *)payload,
        (size_t)payload_len
    );

    int message_length = snprintf(
        tx_buffer,
        sizeof(tx_buffer),
        "%s,CRC:%02X\r\n",
        payload,
        crc
    );

    if (message_length > 0 &&
        message_length < (int)sizeof(tx_buffer))
    {
        HAL_UART_Transmit(
            &huart2,
            (uint8_t *)tx_buffer,
            (uint16_t)message_length,
            100
        );
    }
}

HAL_Delay(1000);
~~~

### UART Packet Format

Each transmitted packet contains:

| Field | Description |
|-------|-------------|
| SEQ | Packet sequence number |
| TEMP | Temperature field |
| STATUS | System status |
| CRC | CRC-8 checksum |

**Example Packet Structure**

~~~text
SEQ:6507,TEMP:25.4,STATUS:OK,CRC:XX
~~~

`XX` represents the calculated CRC-8 value.

**Note:** The temperature value `25.4` is currently a fixed demonstration value.


