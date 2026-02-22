# TCS3448 Python Driver

Python driver for the **ams-OSRAM TCS3448** 14-channel multi-spectral sensor.  
Datasheet: DS001121 v1-01.

## Features

- **ALS (Ambient Light Sensing):** PON, ALS_EN, ATIME, ASTEP, AGAIN, auto_SMUX
- **Wait time (WTIME):** Low-power mode between measurements
- **Interrupt system:** ALS thresholds, persistence, INT pin
- **Flicker detection (FD):** 50/60 Hz detection (LED, fluorescent)
- **GPIO:** Sync/trigger input/output
- **LED driver (LDR):** LED_ACT, LED_DRIVE
- **AGC:** On-chip automatic gain control
- **Device ID:** AUXID, REVID, ID verification

Integration time: `tint = (ATIME+1)*(ASTEP+1)*2.78 µs`

## Requirements

- Python 3.7+
- **Adafruit Blinka** (for I2C on Raspberry Pi / CircuitPython boards)
- Hardware: TCS3448 sensor on I2C (default address 0x59)

Install Blinka on Raspberry Pi:
```bash
pip install adafruit-blinka
```

## Installation

### Option 1: Copy file

Download `tcs3448.py` and place it in your project directory.

### Option 2: pip (from GitHub)

```bash
pip install git+https://github.com/YOUR_USERNAME/tcs3448.git
```

## Usage

### Basic ALS readout

```python
from tcs3448 import TCS3448
import busio
import board

i2c = busio.I2C(board.SCL, board.SDA)
tcs = TCS3448(i2c, atime_steps=29, astep=599, gain_index=8)

ch = tcs.read_channels_dict()
# ch = {"FZ": 1234, "FY": 5678, "NIR": 9012, "VIS": 3456, ...}

if tcs.last_asat:
    tcs.set_gain(tcs.get_gain_index() - 1)  # Reduce on saturation

tcs.power_down()
```

### Flicker detection

```python
tcs = TCS3448(i2c, flicker_enable=True)
fd = tcs.read_fd_status()
# fd["120hz"], fd["100hz"], fd["valid"], ...
```

### Custom I2C address

```python
tcs = TCS3448(i2c, address=0x59)  # default
```

## Channel mapping (auto_SMUX mode 3)

| Index | Name  | Description                    |
|-------|-------|--------------------------------|
| 0     | FZ    | CIE Z                          |
| 1     | FY    | CIE Y                          |
| 2     | FXL   | CIE X long                     |
| 3     | NIR   | Near infrared                  |
| 4     | VIS   | Visible                        |
| 5     | FD    | Flicker                        |
| 6-14  | F1-F8 | Narrow spectral bands (407–748 nm) |
| ...   | ...   | VIS2, VIS3, FD2, FD3           |

## License

MIT License – see [LICENSE](LICENSE) file.
