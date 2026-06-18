# SDT Board Companion (host app)

A desktop GUI for controlling the **SDT Board** (STM32C071, USB-TMC) over SCPI.
Talks to the instrument through PyVISA, plots live measurements, logs to CSV,
and can trigger the bootloader / flash firmware via DFU.

> This is **PC-side software**, not firmware. The on-board firmware lives in
> [`../firmware/`](../firmware/).

## Requirements

- Python 3.10+
- A VISA backend — the pure-Python `pyvisa-py` works out of the box (see below)

```bash
pip install -r requirements.txt
```

## Run

```bash
python main.py
```

The app opens a VISA resource manager and lists connected SDT Boards. The device
enumerates as a USB-TMC instrument with VID `0xCAFE`, PID `0x4000`, and a serial
of the form `SDT_<8charHash>`.

If you do not have NI-VISA installed, force the pure-Python backend by using
`pyvisa.ResourceManager('@py')` (requires `pyvisa-py` + `pyusb`, both in
`requirements.txt`).

## Features

- Live temperature / humidity readout and plotting (matplotlib)
- CSV logging of measurements
- Full SCPI command console
- Sensor / display configuration (conversion rate, averaging, brightness, …)
- DFU helper — reboots the board into the bootloader and flashes firmware via
  `dfu-util` or `STM32_Programmer_CLI` (whichever is on `PATH`)

## SCPI reference

The complete SCPI command set is documented at
<https://bartkepl.github.io/SDT_board/> (see the **Komendy SCPI** section).

## Notes

- `output/` holds runtime CSV logs and packaged builds — it is git-ignored.
