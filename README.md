# Ball-and-Plate Control with Fuzzy Supervision and Neural Networks

This project investigates the control of a two-axis ball-and-plate system using conventional controllers, neural-network approximations, and a fuzzy supervisor. The experimental platform uses an Arduino, two servo motors, and a resistive touchscreen for position measurement. A Python program computes supervisory weights and communicates with the Arduino over a serial connection.

## Control architecture

![Schematic of the project control architecture](images/control_architecture.png)

*Simplified diagram of the software and hardware connections.*

## Project contents

| Path | Contents |
| --- | --- |
| `Arduino_Codes/PID/` | PID controller sketch. |
| `Arduino_Codes/ISMC/` | Integral sliding-mode controller sketch. |
| `Arduino_Codes/STATEFEEDBACK/` | State-feedback controller sketch. |
| `Arduino_Codes/PID_MLP/` | Neural-network approximation associated with PID control. |
| `Arduino_Codes/ISMC_MLP/` | Neural-network approximation associated with integral sliding-mode control. |
| `Arduino_Codes/STATEFEEDBACK_MLP/` | Neural-network approximation associated with state-feedback control. |
| `Arduino_Codes/Final/` | Final controller implementation. |
| `Arduino_Codes/Final_MLP/` | Final MLP-based controller implementation. |
| `Python/ball_plate_fuzzy_supervisor_clean.py` | Fuzzy supervisor, serial communication, data logging, and plotting. |

## Approach

Three controllers—PID, state feedback, and integral sliding-mode control—are developed for the platform. Multilayer perceptrons approximate the individual controllers, while a fuzzy supervisor computes weights used to combine their commands. The experimental work evaluates the resulting control system on the physical device.

## Python supervisor

The Python program imports NumPy, Matplotlib, and pySerial. Install the dependencies in a suitable Python environment:

```bash
python -m pip install numpy matplotlib pyserial
```

The default serial port in the script is `COM12` and the default baud rate is `115200`. Select the port assigned to your device, for example:

```bash
python Python/ball_plate_fuzzy_supervisor_clean.py --port COM12 --baud 115200
```

For supported options, run the script with `--help`. The program writes logs and PDF plots to its own directory. A compatible connected device and matching serial settings are needed for hardware operation.

## Arduino sketches

Open a sketch in the Arduino IDE, select the appropriate board and serial port, and review the pin assignments and connected hardware before uploading. The sketches use the Arduino Servo library; `Final_MLP.ino` also includes AVR-specific support when compiled for AVR targets. The correct board, wiring, calibration, and controller–supervisor pairing should be confirmed for the experimental setup.

## Project team

Amir Hajibeygi, Seyyed Erfan Hosseini, and Ehsan Vafa — Sharif University of Technology.

## Status and reproducibility

This repository organizes the supplied project files. The Python source was checked for syntax; the Arduino sketches, hardware communication, controller behavior, and experimental results have not been independently tested as part of this repository preparation.
