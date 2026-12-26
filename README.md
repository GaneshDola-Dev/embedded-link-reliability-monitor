<div align="center">

# Embedded Linux Industrial Reliability Monitor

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

---

## 🐧 BeagleBone Black Linux Configuration

The BeagleBone Black runs Debian Linux and receives UART packets from the STM32F407.

### 1. Enable UART1

Edit the boot configuration file:

~~~bash
sudo nano /boot/uEnv.txt
~~~

For the device-tree overlay configuration used in this project, ensure the following lines are present:

~~~text
enable_uboot_overlays=1
uboot_overlay_addr0=/lib/firmware/BB-UART1-00A0.dtbo
~~~

Verify that the overlay file exists and is supported by the installed Debian image.

Reboot the BeagleBone:

~~~bash
sudo reboot
~~~

After reconnecting, verify the UART device:

~~~bash
ls -l /dev/ttyS1
~~~

### 2. Configure UART Communication

Configure the UART interface for 115200 baud:

~~~bash
stty -F /dev/ttyS1 115200 raw -echo
~~~

### 3. Verify I2C Interface

Check available I2C devices:

~~~bash
ls /dev/i2c-*
~~~

Expected device:

~~~text
/dev/i2c-2
~~~

Scan the I2C bus:

~~~bash
i2cdetect -y -r 2
~~~

Expected OLED address:

~~~text
0x3C
~~~

**Note:** UART overlay configuration can vary between BeagleBone Debian images and kernel versions.

---

## 💻 Embedded Linux C++ Monitor

The monitoring application is implemented in **C++11** and runs directly on the BeagleBone Black.

### Main Responsibilities

- Read UART packets from `/dev/ttyS1`.
- Extract packet sequence numbers.
- Validate packet formatting.
- Recalculate and verify CRC-8.
- Detect missing sequence numbers.
- Track received and missing packets.
- Calculate communication reliability.
- Display monitoring results in the terminal.
- Update the SSD1306 OLED.

### CRC Validation

The receiver extracts the payload and received CRC value.

It then recalculates CRC-8 using the same algorithm as the STM32 firmware.

**Validation Logic**

1. Receive a UART frame.
2. Locate the `,CRC:` separator.
3. Extract the payload.
4. Calculate CRC-8.
5. Compare calculated CRC with received CRC.
6. Report a CRC error if the values do not match.

### Missing Packet Detection

Each UART packet contains an incrementing sequence number.

The receiver compares the current sequence number with the previous valid sequence number.

**Expected Sequence**

~~~text
100 → 101 → 102 → 103 → 104
~~~

**Example Missing Packet**

~~~text
100 → 101 → 104
~~~

Detected missing packets:

~~~text
102, 103
~~~

### Communication Reliability

Communication reliability is calculated using:

**Reliability (%) = Received / (Received + Missing) × 100**

For example:

| Metric | Value |
|--------|-------|
| Received Packets | 80 |
| Missing Packets | 20 |
| Reliability | 80% |

This metric estimates packet delivery based on observed sequence numbers.

### Example Terminal Output

~~~text
SEQ: 6496 TEMP: 25.4 STATUS: OK CRC:72 | Received:10 Missing:0 Reliability:100.0%

[CORRUPT] Bad SEQ: SEQ:6500,TEMP:25.4,STATUS:OK

[MISSING] 4 packet(s) between SEQ:6496 and SEQ:6501

[CRC ERROR] Expected b7 got c3 | SEQ:6507,TEMP:25.4,STATUS:OK,CRC:C3
~~~

---

## 📟 SSD1306 OLED Display

A **128x32 SSD1306 OLED** is connected to the BeagleBone Black through I2C2.

The OLED provides real-time communication statistics without requiring a connected terminal.

### Display Layout

| OLED Page | Display | Description |
|-----------|---------|-------------|
| Page 0 | S:6516 | Latest Sequence Number |
| Page 1 | C:55 | Received CRC |
| Page 2 | R:24 | Total Received Packets |
| Page 3 | Rel:80% | Communication Reliability |

### OLED Driver

The project uses the SSD1306 Linux driver from:

https://github.com/armlabs/ssd1306_linux

The following driver files are included:

- `ssd1306.c`
- `ssd1306.h`
- `linux_i2c.c`
- `linux_i2c.h`
- `font.h`

**Important Driver Note**

The function:

`ssd1306_oled_set_XY(x, y)`

expects the OLED page index (0-3), not pixel row coordinates.

---

## 🔨 Build and Run

The monitoring application is compiled directly on the BeagleBone Black using GCC and G++.

### Step 1: Open the Project Directory

~~~bash
cd beaglebone
~~~

### Step 2: Compile SSD1306 Driver

~~~bash
gcc -c ssd1306.c -o ssd1306.o
~~~

### Step 3: Compile Linux I2C Driver

~~~bash
gcc -c linux_i2c.c -o linux_i2c.o
~~~

### Step 4: Compile C++ Monitor

~~~bash
g++ -std=c++11 -c monitor.cpp -o monitor.o
~~~

### Step 5: Link Object Files

~~~bash
g++ monitor.o ssd1306.o linux_i2c.o -o monitor
~~~

### Step 6: Execute Monitor

~~~bash
./monitor
~~~

### Expected Behavior

After execution:

- UART packets are received from the STM32F407.
- Packet sequence numbers are monitored.
- CRC-8 validation is performed.
- Communication reliability is calculated.
- Terminal logs are updated.
- OLED statistics are refreshed.

---

## 🧪 Fault Injection Testing

Fault injection testing was performed to evaluate communication monitoring under interrupted UART transmission.

### Test Procedure

| Step | Action | Observation |
|------|--------|-------------|
| 1 | Start the monitoring application | Normal packet reception |
| 2 | Observe communication | Reliability at 100% |
| 3 | Disconnect STM32 TX to BBB RX for approximately 2 seconds | Packet reception interrupted |
| 4 | Reconnect UART signal | Communication resumes |
| 5 | Observe terminal | Missing packets detected |
| 6 | Observe OLED | Reliability statistics updated |

### Error Detection

The monitoring application reports three categories of communication errors.

**1. Missing Packets**

~~~text
[MISSING] 4 packet(s) between SEQ:6496 and SEQ:6501
~~~

**2. CRC Errors**

~~~text
[CRC ERROR] Expected b7 got c3
~~~

**3. Corrupted Frames**

~~~text
[CORRUPT] Bad SEQ
~~~

### 📊 Test Results

| Test Parameter | Result |
|----------------|--------|
| UART Baud Rate | 115200 |
| Transmission Interval | 1 second |
| CRC Algorithm | CRC-8 |
| Normal Reliability | 100.0% |
| Fault-Test Reliability | Approximately 76.0% |
| Error Detection | CRC, Missing Sequence, Corrupt Frame |
| OLED Interface | I2C2 |
| OLED Address | 0x3C |

### Key Observations

- Normal UART communication achieved 100% observed packet reliability.
- Interrupting the UART connection resulted in missing packets.
- The receiver detected sequence discontinuities.
- The OLED displayed updated reliability statistics.
- Communication monitoring resumed after reconnection.

**Note:** The approximately 76% reliability value is an example test observation. Results depend on the number of packets included in the calculation. A disconnected UART wire does not necessarily produce CRC or malformed-frame errors.

---

## 📂 Repository Structure

~~~text
embedded-link-reliability-monitor/
│
├── README.md
├── .gitignore
│
├── stm32/
│   └── main.c
│
├── beaglebone/
│   ├── monitor.cpp
│   ├── ssd1306.c
│   ├── ssd1306.h
│   ├── linux_i2c.c
│   ├── linux_i2c.h
│   └── font.h
│
└── docs/
    └── screenshots/
~~~

### Project Files

| File | Description |
|------|-------------|
| `stm32/main.c` | STM32 UART transmitter firmware |
| `beaglebone/monitor.cpp` | Linux UART monitoring application |
| `ssd1306.c` | OLED display driver |
| `ssd1306.h` | OLED driver header |
| `linux_i2c.c` | Linux I2C communication |
| `linux_i2c.h` | I2C interface definitions |
| `font.h` | OLED character font |
| `docs/screenshots/` | Project screenshots |

---

## 📚 Acknowledgments

The SSD1306 OLED driver files are based on the open-source project:

**https://github.com/armlabs/ssd1306_linux**

The driver is distributed under the MIT License.

The original license and copyright notices should be retained.

---

## 👨‍💻 Author

**Ganesh Dola**

M.Sc. Mechatronics Engineering  
Hochschule Kaiserslautern, Germany

**Technical Interests**

Embedded Systems | Firmware Development | Embedded Linux | Sensor Integration | Communication Protocols

---

### ⭐ Project Summary

This project demonstrates practical experience in:

- STM32 firmware development using Embedded C
- UART communication between microcontrollers and Linux systems
- CRC-based data integrity validation
- Embedded Linux application development using C++11
- I2C peripheral integration
- Communication reliability monitoring
- Hardware fault injection and debugging

---

**Developed by Ganesh Dola**

