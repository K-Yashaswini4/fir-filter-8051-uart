# FIR Low-Pass Filter on an 8051 Microcontroller over UART

Real-time FIR filtering split between a PC and a Pt-51 board (AT89C5131, 8051 family). A Python script generates a test signal and streams it to the board over UART at 4800 baud. The microcontroller filters the samples in Embedded C and sends them back, and the script plots the input against the output.

Lab project, Microprocessors Lab, IIT Bombay.

## Data flow

1. The PC generates a sine wave, scales it to millivolts and sends each sample as a 4-character frame.
2. The 8051 receives the samples through an interrupt-driven UART routine (Timer 1 as the baud-rate generator) and buffers them.
3. An 8-tap FIR filter is applied to the buffer, and the filtered samples are transmitted back.
4. The PC receives them and plots the input and output together (`output.png`).

## Filter design

The filter was designed in Python with `scipy.signal.firwin`: 8 taps, a 2 kHz cutoff and a 20 kHz sampling rate. The coefficients are hard-coded in `proj.c`:

```
0.0088, 0.0479, 0.1640, 0.2793, 0.2793, 0.1640, 0.0479, 0.0088
```

The coefficients are symmetric, so the filter has linear phase. The frequency response is plotted in the design notebook.

## Files

| File | Description |
|---|---|
| `proj.c` | 8051 firmware: UART interrupts, sample buffering, FIR convolution |
| `proj.uvproj` | Keil µVision project |
| `Lab10_Example.py` | PC side: signal generation, serial I/O with PySerial, plotting |
| `Untitled14.ipynb` | Coefficient design and frequency response |
| `output.png` | Input and filtered output |

## Running

1. Open `proj.uvproj` in Keil µVision, build it and flash the hex file to the Pt-51 board.
2. Set the serial port in `Lab10_Example.py` (for example `serial.Serial("COM3", 4800)`).
3. Install the dependencies with `pip install pyserial numpy matplotlib scipy` and run `python Lab10_Example.py`.
