# 📶 FIR Low-Pass Filter on an 8051 Microcontroller via UART

A **real-time FIR filtering** setup that splits work between a PC and an **8051-based Pt-51 board**: Python generates a test signal and streams it over **UART**, the microcontroller filters it in **Embedded C**, and the filtered samples are sent back and plotted.

> Lab project · Microprocessors Lab, IIT Bombay

---

## 🔁 Pipeline

```
 Python (PC)                      Pt-51 (AT89C5131)
 ────────────                     ─────────────────
 generate sine wave
 scale to mV, 4-char frames ──UART 4800 baud──▶ receive samples
                                               8-tap FIR (Embedded C)
 plot input vs. output  ◀──────UART──────────  transmit filtered samples
```

## 🧮 Filter design

- Designed in Python with `scipy.signal.firwin`: **8 taps**, **2 kHz cutoff**, 20 kHz sampling rate.
- The coefficients are hard-coded into `proj.c`:
  `[0.0088, 0.0479, 0.1640, 0.2793, 0.2793, 0.1640, 0.0479, 0.0088]` (symmetric, so linear phase).
- The frequency response is plotted in the design notebook.

## 📁 Files

| File | Description |
|---|---|
| `proj.c` | Embedded C for the 8051: interrupt-driven UART (Timer 1), sample buffering, FIR convolution |
| `proj.uvproj` | Keil µVision project |
| `Lab10_Example.py` | PC side: signal generation, UART send/receive with PySerial, plotting |
| `Untitled14.ipynb` | FIR coefficient design and frequency response (SciPy) |
| `output.png` | Input vs. filtered output |

## ▶️ Running

1. Open `proj.uvproj` in **Keil µVision**, build, and flash the hex to the Pt-51 board.
2. Set the COM port in `Lab10_Example.py` (`serial.Serial("COM3", 4800)`).
3. `pip install pyserial numpy matplotlib scipy`, then run `python Lab10_Example.py`.

## 🧰 Tech

`Embedded C` · `8051 / AT89C5131` · `Keil µVision` · `Python` · `PySerial` · `SciPy`
