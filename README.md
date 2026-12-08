# Tiger Programmer V2

A GUI application for controlling relay systems with an FT232H interface. The repository contains a Tkinter application (`Gui.py`) and a PyQt5 application (`main.py`). Both drive the same kind of relay panel: ten relays on an FTDI FT232H, a levels sheet with CSV import and export, and a shared log.

## Status

v1.0.0 (2025-03-19) is the current release. The git history is three commits on that date: the initial source (`ef2c105`), the first README and `requirements.txt` (`f0d51b0`), and the version-history update (`69089a0`). The v1.1.0 and v1.2.0 items in Version History are still plans.

- `program_start.bat` starts the PyQt5 application (`main.py`). When USB device `0403:6014` is absent, `relay_control.py` logs simulation mode and the window still opens.
- `run_relay_gui.bat` starts the Tkinter application. It looks for the same USB device and exits when the device is missing. The script invokes `GUI.py`, which is `Gui.py` on Windows.
- `program_start.bat` renames `logging.py` to `logging.py.bak` while Python runs, because that filename shadows the standard-library `logging` module, then restores it.
- `dialog_methods.py` holds extra Tkinter handlers. No other module imports it.

## Features

- Relay control for relays 0–9, including sequence modes and keyboard digits in the Tkinter UI
- FT232H GPIO through pyftdi (`ftdi://ftdi:232h/1`)
- CSV import and export of the levels sheet
- On-screen log, plus `program_start_log.txt` from `program_start.bat`
- Simulation mode in the PyQt5 relay page when the FT232H is absent

## Prerequisites

### Python

Python 3.9 or newer.

The sources themselves run on Python 3.6 or newer: `Gui.py` starts with `#!/usr/bin/env python3`, the modules use f-strings, and they do not use newer syntax. `pyftdi` 0.53.3, the minimum version in `requirements.txt`, also requires Python >= 3.6. The pin is `pyftdi>=0.53.3` with no upper bound, and current pyftdi releases require Python 3.9 or newer, so install the requirements with Python 3.9+.

The Windows launchers call `python` and, when present, `venv\Scripts\activate.bat`.

### Python packages

Install the FTDI stack from `requirements.txt`:

- `pyusb` >= 1.0.2
- `pyftdi` >= 0.53.3
- `adafruit-blinka` >= 8.0.0
- `adafruit-circuitpython-ft232h` >= 2.0.0

`main.py` and `Gui.py` set `BLINKA_FT232H=1` for Adafruit Blinka. The relay GPIO path uses `pyftdi.gpio.GpioMpsseController` and `usb.core` directly.

The PyQt5 modules (`main.py`, `relay_control.py`, `levels_sheet_page.py`, `gui_logger.py`) import PyQt5. Install it alongside the requirements file:

```
pip install PyQt5
```

The Tkinter application uses the standard-library `tkinter` module. A full CPython install on Windows includes it. On Linux, install the distro package that provides Tk (for example `python3-tk`) when `import tkinter` fails.

### FT232H drivers

Hardware is an FTDI FT232H, USB vendor `0x0403`, product `0x6014`. `program_start.bat`, `run_relay_gui.bat`, `relay_control.py`, and `test_usb.py` all look up that id.

pyftdi is configured with the libusb-1.0 backend. `main.py`, `Gui.py`, and both batch launchers set:

- `BLINKA_FT232H=1`
- `PYFTDI_BACKEND=libusb1`

The chip is opened as `ftdi://ftdi:232h/1`.

Install a libusb-1.0 driver for that interface:

- **Windows.** Bind USB device `0403:6014` to WinUSB, libusbK, or libusb-win32. [Zadig](https://zadig.akeo.ie/) is the usual installer. `run_relay_gui.bat` tells you to check the connection and drivers when the device is missing.
- **Linux.** Install libusb-1.0 (the `libusb-1.0-0` package on Debian and Ubuntu) so pyusb can open the device. Your user needs permission to claim the USB interface (typically a udev rule for `0403:6014` or membership of the `plugdev` group).

## Installation

1. Clone this repository.
2. Use Python 3.9 or newer (see Prerequisites).
3. Install the Python packages:

   ```
   pip install -r requirements.txt
   pip install PyQt5
   ```

   `PyQt5` is only required for `main.py`. The Tkinter application needs the packages in `requirements.txt` and `tkinter`.
4. Install the libusb driver for the FT232H and connect the device.
5. On Windows, run `program_start.bat` (PyQt5) or `run_relay_gui.bat` (Tkinter).

## Usage

1. Launch `program_start.bat` or `run_relay_gui.bat`.
2. Use the Relay Control tab to switch relays and run the sequence modes.
3. Use the Levels Sheet tab to edit channels and scenes, and to import or export CSV.

To start either GUI without the batch files, set `BLINKA_FT232H=1` and `PYFTDI_BACKEND=libusb1`, then run `python main.py` or `python Gui.py`. On Windows, move `logging.py` aside first so it does not shadow the standard library. `program_start.bat` does that rename for you.

`test_usb.py` prints the interpreter path and whether USB `0403:6014` is present. `test_logging.py` prints whether `import logging` resolves.

## Project structure

```
.
├── .gitignore              Python, virtualenv, IDE, *.bak, program_start_log.txt, *.csv
├── Gui.py                  Tkinter GUI: relay page, levels sheet, CSV, shared log
├── GU.py.bak2              Earlier saved copy of the Tkinter GUI
├── README.md               This file
├── custom_logging.py       Re-exports stdlib logging and the gui_logger helpers
├── dialog_methods.py       Tkinter Program Scene and Allocate to Zones handlers
├── gui_logger.py           PyQt5 log widget (thread-safe signals)
├── levels_sheet_page.py    PyQt5 levels-sheet tab (15 columns, CSV, scene play)
├── logging.py              Same wrapper as custom_logging.py; shadows stdlib logging
├── main.py                 PyQt5 entry point: tabs, dark theme, global log
├── program_start.bat       Windows launcher for main.py (probe, reset, then GUI)
├── relay_control.py        PyQt5 relay widget and FT232H GPIO (or simulation)
├── requirements.txt        pyusb, pyftdi, adafruit-blinka, adafruit-circuitpython-ft232h
├── run_relay_gui.bat       Windows launcher for the Tkinter GUI (GUI.py)
├── test_logging.py         Prints the interpreter and the logging import
└── test_usb.py             Prints the interpreter and searches for the FT232H
```

`levels_sheet_page.py` is the PyQt5 levels sheet: Channel, Zone, Dim Ref, Name, Type, and ten scene columns, with CSV import and export. `Gui.py` contains the Tkinter equivalent (`ChannelConfigPage`) in the same file as its relay page.

## Version History

### v1.0.0 (2025-03-19) - Initial Release

The date is the commit date of the initial source and the v1.0.0 README (`ef2c105`, `f0d51b0`, `69089a0`).

#### Core Features

- Basic relay control functionality through the GUI
- FT232H hardware integration with error handling
- CSV data import and export
- Logging

#### Components

- `Gui.py`: Tkinter GUI with relay controls and the levels sheet
- `relay_control.py`: PyQt5 relay control and FT232H GPIO
- `levels_sheet_page.py`: PyQt5 levels-sheet tab
- `main.py`: PyQt5 entry point
- `program_start.bat`: Windows launcher, environment setup, and device probe
- `run_relay_gui.bat`: Windows launcher for the Tkinter GUI

#### Technical Details

- Python implementation
- Adafruit Blinka environment variable plus pyftdi's libusb-1.0 backend
- PyQt5 path continues in simulation mode when the FT232H is absent
- `program_start.bat` writes `program_start_log.txt`

#### Dependencies

- pyusb >= 1.0.2
- pyftdi >= 0.53.3
- adafruit-blinka >= 8.0.0
- adafruit-circuitpython-ft232h >= 2.0.0
- PyQt5 (PyQt5 application only; standard-library tkinter for `Gui.py`)

### Future Versions

#### Planned for v1.1.0

- Enhanced error handling
- Additional hardware support
- UI improvements
- Performance optimizations

#### Planned for v1.2.0

- Extended CSV functionality
- Additional data export formats
- User configuration options

## Licence

No licence specified.

## Author

AxiumDND
