# ECE 528/L Homework 3

Cristian Garcia, Fall 2026

Register names and bit positions are from the MSP432P4xx Technical Reference Manual (SLAU356I), Chapter 24 (eUSCI_A UART mode) and Chapter 25 (eUSCI SPI mode). All code assumes SMCLK = 12 MHz from `Clock_Init48MHz()`.

---

## 1. eUSCI_A UART Registers

**UCAxBRW (Baud Rate Control Word):** Holds the 16-bit clock prescaler `UCBRx`. The UART's clock source (BRCLK) is divided by this value to produce the bit timing. Together with UCAxMCTLW, it sets the baud rate. It can only be changed while UCSWRST = 1.

**UCAxMCTLW (Modulation Control Word):** Handles the part of the divider that isn't a whole number. When BRCLK divided by the baud rate isn't an integer, the modulator stretches some bit periods by one clock so the average baud rate comes out right.

| Bits | Field | Function |
|---|---|---|
| 15–8 | UCBRSx | Second modulation stage pattern |
| 7–4 | UCBRFx | First modulation stage (only used when UCOS16 = 1) |
| 0 | UCOS16 | Oversampling mode enable |

**UCAxCTLW0 (Control Word 0):** The main configuration register. It sets the frame format and clock source, and holds the module in reset during setup.

| Bits | Field | Function |
|---|---|---|
| 15 | UCPEN | Parity enable |
| 14 | UCPAR | Odd (0) or even (1) parity |
| 13 | UCMSB | LSB first (0) or MSB first (1) |
| 12 | UC7BIT | 8-bit (0) or 7-bit (1) data |
| 11 | UCSPB | One (0) or two (1) stop bits |
| 10–9 | UCMODEx | `00` UART, `01` idle-line multiprocessor, `10` address-bit multiprocessor, `11` UART with automatic baud-rate detection |
| 8 | UCSYNC | Asynchronous (0) or synchronous (1); must be 0 for UART |
| 7–6 | UCSSELx | Clock source: `00` UCLK, `01` ACLK, `10` or `11` SMCLK |
| 0 | UCSWRST | Software reset. 1 holds the module in reset (reset value), 0 releases it |

**UCAxRXBUF (Receive Buffer):** Bits 7–0 hold the last complete character received from the RX shift register. Reading it clears UCRXIFG and the receive error flags in UCAxSTATW.

**UCAxTXBUF (Transmit Buffer):** Writing a byte to bits 7–0 queues it for transmission. The hardware moves it into the TX shift register and shifts it out on UCAxTXD. Writing it clears UCTXIFG.

## 2. UCAxSTATW Status Register

UCAxSTATW reports the current state of the UART: whether it's busy and whether the last received character had errors. It also has the UCLISTEN bit, which enables loopback mode (TX fed back internally to RX).

| Question | Bit(s) | Notes |
|---|---|---|
| Is the UART transmitting? | **UCBUSY** (bit 0) | 1 while a transmit **or** receive is in progress |
| Framing error | **UCFE** (bit 6) | Character received with a low stop bit |
| Overrun error | **UCOE** (bit 5) | A new character arrived before the previous one was read |
| Parity error | **UCPE** (bit 4) | Parity didn't match (only when UCPEN = 1) |
| Any receive error | **UCRXERR** (bit 2) | Set when UCFE, UCOE or UCPE is set |

UCAxSTATW doesn't have a bit for unread RX data. That's **UCRXIFG**, bit 0 of the **UCAxIFG** register, which is set when UCAxRXBUF holds a complete character and cleared when UCAxRXBUF is read.

Since UCBUSY covers both directions, a transmit-only check is better done with UCAxIFG: **UCTXIFG** (bit 1) means UCAxTXBUF is empty, and **UCTXCPTIFG** (bit 3) means the whole byte has been shifted out.

## 3. UCAxBRW for 115200 Baud

The divider is the clock frequency over the baud rate:

$$N = \frac{f_{BRCLK}}{\text{baud rate}} = \frac{12{,}000{,}000}{115{,}200} = 104.1\overline{6}$$

In low-frequency mode (UCOS16 = 0), the prescaler is the integer part of N:

$$\text{UCBRx} = \text{INT}(N) = \text{INT}(104.1\overline{6}) = 104$$

$$\boxed{\text{UCA3BRW} = 104 = \texttt{0x0068}}$$

The leftover fraction (0.167) is small. Ignoring it (UCBRSx = 0) gives

$$\text{actual baud} = \frac{12{,}000{,}000}{104} = 115{,}384.6$$

$$\text{error} = \frac{115{,}384.6 - 115{,}200}{115{,}200} \times 100\% \approx 0.16\%$$

which is well within UART tolerance. For a closer match, Table 24-4 of the TRM gives UCBRSx = `0x11` for a fractional part of 0.167.

TI's recommended setting for this case (TRM Table 24-5) uses oversampling instead: UCOS16 = 1, UCBRx = 6, UCBRFx = 8 and UCBRSx = `0x20`. In that mode,

$$\text{UCBRx} = \text{INT}\!\left(\frac{N}{16}\right) = \text{INT}(6.51) = 6$$

$$\text{UCBRFx} = \text{INT}\big((6.51 - 6) \times 16\big) = \text{INT}(8.17) = 8$$

## 4. UART2_Init

### (a) Function

The homework lists P3.2 as UCA2TXD and P3.3 as UCA2RXD, but on the MSP432P401R it's the other way around: **P3.2 is UCA2RXD and P3.3 is UCA2TXD**. Both pins use their primary module function, so the setup code is the same either way. The waveform in part (b) is on P3.3.

CTLW0 value while held in reset:

| Setting | Field | Mask |
|---|---|---|
| No parity | UCPEN = 0 | `0x0000` |
| MSB first | UCMSB = 1 | `0x2000` |
| 8-bit data | UC7BIT = 0 | `0x0000` |
| 1 stop bit | UCSPB = 0 | `0x0000` |
| UART mode | UCMODEx = 00 | `0x0000` |
| Asynchronous | UCSYNC = 0 | `0x0000` |
| SMCLK | UCSSELx = 10 | `0x0080` |
| Hold in reset | UCSWRST = 1 | `0x0001` |

$$\texttt{0x2000} \;|\; \texttt{0x0080} \;|\; \texttt{0x0001} = \texttt{0x2081}$$

```c
#include "msp.h"

void UART2_Init(void)
{
    // Hold eUSCI_A2 in reset while configuring it
    EUSCI_A2->CTLW0 |= 0x0001;

    // No parity, MSB first, 8 data bits, 1 stop bit, UART mode,
    // asynchronous, SMCLK, still in reset
    EUSCI_A2->CTLW0 = 0x2081;

    // 12 MHz / 115200 = 104.17 -> UCBRx = 104
    EUSCI_A2->BRW = 104;

    // Clear UCBRSx, UCBRFx and UCOS16 (no modulation, no oversampling)
    EUSCI_A2->MCTLW &= ~0xFFF1;

    // P3.2 (UCA2RXD) and P3.3 (UCA2TXD): primary module function
    P3->SEL0 |=  0x0C;
    P3->SEL1 &= ~0x0C;

    // Release the module from reset
    EUSCI_A2->CTLW0 &= ~0x0001;

    // Interrupts not used
    EUSCI_A2->IE &= ~0x000F;
}
```

### (b) TX Waveform for 0xF1 then 0x55

The line idles high. Each byte is a frame of 10 bits: a start bit (0), 8 data bits, and a stop bit (1). Since the module is set to MSB first, D7 goes out first.

$$\texttt{0xF1} = 1111\,0001_b \qquad \texttt{0x55} = 0101\,0101_b$$

$$T_{bit} = \frac{1}{115{,}200} = 8.68\ \mu\text{s} \qquad T_{frame} = 10 \times 8.68\ \mu\text{s} = 86.8\ \mu\text{s}$$

| Bit | Start | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 | Stop |
|---|---|---|---|---|---|---|---|---|---|---|
| 0xF1 | 0 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 | 1 |
| 0x55 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 1 |

Between the two frames, the line stays high (idle) for 50 ms, which is about 576 bit times, so the gap is drawn with a break.

![UART TX waveform](images/uart_waveform.png)

### (c) Oscilloscope capture

The scope was set to 10 ms/div so both frames and the delay between them fit on the screen. At that scale each 86.8 µs frame is narrower than a pixel column, so it shows up as a thin pulse down to the low level. The cursors measure ΔX = 50.00 ms between the two frames, which matches the 50 ms delay in the code.

![UART scope capture](images/uart_scope.png)

## 5. eUSCI_B and SPI vs. UART

The eUSCI_B module handles **synchronous** serial communication. It can run in **SPI** mode or **I²C** mode. Unlike eUSCI_A, it has no UART mode.

| | SPI | UART |
|---|---|---|
| **Synchronization** | Synchronous. Both sides follow a shared clock line. | Asynchronous. No shared clock; each side times bits from its own clock, and the start bit marks the beginning of each frame. |
| **Clocking** | The controller drives SCLK, and data is shifted on its edges. The clock speed can change freely, and the peripheral just follows it. | Both sides must be set to the same baud rate ahead of time. Clock mismatches cause bit errors. |
| **Signaling** | Separate lines for clock (SCLK), data out (MOSI), data in (MISO), and usually a chip select (CS) per peripheral. Full duplex. | Two data lines (TX and RX) plus ground. Each line goes one way. Point-to-point between two devices. |
| **Data framing** | No start or stop bits. A transfer is just a stream of bits clocked out while CS is asserted. | Each character is framed by a start bit, data bits, optional parity and one or two stop bits. |

## 6. SPI Signals

### (a) Signal roles

- **SCLK (Serial Clock):** Driven by the controller. Each clock edge shifts or samples one bit, so it sets the timing and speed of the transfer.
- **CS (Chip Select):** Driven by the controller, usually active low. It selects which peripheral is part of the transfer. Peripherals whose CS isn't asserted ignore the bus and leave MISO in high impedance.
- **MISO (Main In, Sub Out):** Data from the peripheral to the controller.
- **MOSI (Main Out, Sub In):** Data from the controller to the peripheral.

### (b) Multiple CS lines asserted at once

Every selected peripheral drives MISO at the same time. If one drives a 1 while another drives a 0, the two outputs fight each other (bus contention). The MSP432 reads a corrupted value, and the conflicting outputs can draw excess current. On top of that, every selected peripheral receives the same MOSI data and acts on it, so a command meant for one device is also run by the others. The controller should only ever assert one CS at a time.

## 7. UCBxCTLW0 Register

### (a) Function

UCBxCTLW0 is the main configuration register for the eUSCI_B module. It chooses between SPI and I²C, sets controller or peripheral mode, the clock phase and polarity, bit order, character length and clock source, and holds the module in reset (UCSWRST) while it's being configured. Most of its bits can only be changed while UCSWRST = 1.

### (b) Bits for SPI mode

| Bit(s) | Field | Value for SPI | Description |
|---|---|---|---|
| 15 | UCCKPH | 0 or 1 | Clock phase. 0: data changes on the first SCLK edge and is captured on the next. 1: data is captured on the first edge and changes on the next. |
| 14 | UCCKPL | 0 or 1 | Clock polarity. 0: SCLK idles low. 1: SCLK idles high. |
| 13 | UCMSB | 0 or 1 | 0: LSB first. 1: MSB first. |
| 12 | UC7BIT | 0 or 1 | 0: 8-bit data. 1: 7-bit data. |
| 11 | UCMST | 1 for controller | 0: peripheral (slave) mode. 1: controller (master) mode. |
| 10–9 | UCMODEx | `00`, `01` or `10` | `00`: 3-pin SPI. `01`: 4-pin SPI, STE active high. `10`: 4-pin SPI, STE active low. (`11` is I²C.) |
| 8 | UCSYNC | **1** | Must be set for SPI (synchronous mode). |
| 1 | UCSTEM | 0 or 1 | In 4-pin controller mode, 0 uses STE to detect conflicts with other controllers, and 1 uses STE as the peripheral's enable signal. Ignored in 3-pin mode. |
| 0 | UCSWRST | 1, then 0 | Set to 1 while configuring, then cleared to start the module. |

TI's UCCKPH is the inverse of the usual CPHA convention. Standard SPI modes map as follows:

| SPI mode | CPOL | CPHA | UCCKPL | UCCKPH |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 0 | 0 |
| 2 | 1 | 0 | 1 | 1 |
| 3 | 1 | 1 | 1 | 0 |

### (c) Clock source field

The clock source is selected by **UCSSELx, bits 7–6**. It only applies in controller mode; in peripheral mode the module always uses the external UCxCLK.

| UCSSELx | Mask | Clock source |
|---|---|---|
| `00` | `0x0000` | Reserved |
| `01` | `0x0040` | ACLK |
| `10` | `0x0080` | SMCLK |
| `11` | `0x00C0` | SMCLK |

## 8. EUSCI_B0_SPI_Init

### (a) Function

SPI mode 0 means CPOL = 0 and CPHA = 0, which on the MSP432 is UCCKPL = 0 and **UCCKPH = 1**.

CTLW0 value while held in reset:

| Setting | Field | Mask |
|---|---|---|
| Mode 0 phase | UCCKPH = 1 | `0x8000` |
| Mode 0 polarity | UCCKPL = 0 | `0x0000` |
| MSB first | UCMSB = 1 | `0x2000` |
| 8-bit data | UC7BIT = 0 | `0x0000` |
| Controller mode | UCMST = 1 | `0x0800` |
| 3-pin SPI | UCMODEx = 00 | `0x0000` |
| Synchronous | UCSYNC = 1 | `0x0100` |
| SMCLK | UCSSELx = 10 | `0x0080` |
| Hold in reset | UCSWRST = 1 | `0x0001` |

$$\texttt{0x8000} \;|\; \texttt{0x2000} \;|\; \texttt{0x0800} \;|\; \texttt{0x0100} \;|\; \texttt{0x0080} \;|\; \texttt{0x0001} = \texttt{0xA981}$$

The SPI clock is BRCLK divided by UCBRx:

$$\text{UCBRx} = \frac{f_{BRCLK}}{f_{SCLK}} = \frac{12\ \text{MHz}}{1\ \text{MHz}} = 12 = \texttt{0x000C}$$

Since the module is in 3-pin mode, chip select is a plain GPIO output on P9.0, driven high (inactive) at startup.

```c
#include "msp.h"

void EUSCI_B0_SPI_Init(void)
{
    // Hold eUSCI_B0 in reset while configuring it
    EUSCI_B0->CTLW0 |= 0x0001;

    // Mode 0 (UCCKPH = 1, UCCKPL = 0), MSB first, 8-bit data,
    // controller mode, 3-pin SPI, synchronous, SMCLK, still in reset
    EUSCI_B0->CTLW0 = 0xA981;

    // 12 MHz / 12 = 1 MHz SPI clock
    EUSCI_B0->BRW = 0x000C;

    // P1.5 (UCB0CLK), P1.6 (UCB0SIMO), P1.7 (UCB0SOMI): primary module function
    P1->SEL0 |=  0xE0;
    P1->SEL1 &= ~0xE0;

    // P9.0: GPIO output for the active-low chip select, start high (not selected)
    P9->SEL0 &= ~0x01;
    P9->SEL1 &= ~0x01;
    P9->DIR  |=  0x01;
    P9->OUT  |=  0x01;

    // Release the module from reset
    EUSCI_B0->CTLW0 &= ~0x0001;

    // Interrupts not used
    EUSCI_B0->IE &= ~0x0003;
}
```

### (b) Waveforms for 0x57

$$\texttt{0x57} = 0101\,0111_b$$

Sent MSB first, the bits go out in the order 0, 1, 0, 1, 0, 1, 1, 1. At 1 MHz, each bit takes 1 µs, so the byte takes 8 µs.

In mode 0, SCLK idles low. The first bit has to be on MOSI before the first rising edge, so it's placed on the line when CS goes low. The peripheral samples MOSI on each rising edge, and the controller changes MOSI on each falling edge. After the eighth bit, SCLK goes back to idle and CS goes high.

![SPI waveform](images/spi_waveform.png)

### (c) Oscilloscope capture

CH1 (yellow) is SCLK, CH2 (purple) is MOSI and the white reference trace is CS. The scope measures SCLK at 1.000 MHz with a 500 ns high time, so each bit takes 1 µs. CS stays low for the 8 clock pulses (8 µs), and MOSI reads 0, 1, 0, 1, 0, 1, 1, 1 on the eight rising edges, which is 0x57 sent MSB first. SCLK idles low, which confirms mode 0.

![SPI scope capture](images/spi_scope.png)

## References

1. [MSP432P4xx SimpleLink Microcontrollers Technical Reference Manual (SLAU356I)](https://web.archive.org/web/20200402132841/http:/www.ti.com/lit/ug/slau356i/slau356i.pdf): Chapter 24, eUSCI UART mode (Tables 24-4, 24-5, 24-8 to 24-14, 24-18); Chapter 25, eUSCI SPI mode (Table 25-12)
2. [MSP432P401R Datasheet](https://www.ti.com/lit/ds/slas826e/slas826e.pdf)
3. [MSP432P4xx pin function table](https://ndroid.github.io/msp432-core/pins/msp432p4xx_hdr_pin_table.pdf)
