# Ball-and-Plate Control with Fuzzy Supervision and Neural Networks

**EXPERIMENTAL CONTROL · MACHINE LEARNING**  
[Research portfolio](https://github.com/AmirHajibeygi) · [All projects](https://github.com/AmirHajibeygi?tab=repositories)

---

<div align="center">

<img src="images/Figure_01.png" alt="Photograph of the experimental ball-and-plate platform." width="680">

<sub>Photograph of the experimental ball-and-plate platform.</sub>

</div>

## Project at a glance

| | |
| --- | --- |
| **Problem** | How can a two-axis ball-and-plate system be balanced using multiple control strategies? |
| **Method** | Combine conventional controllers, neural approximations and a fuzzy supervisor on an Arduino-based experimental platform. |
| **Result and scope** | The repository includes experimental figures and code; hardware behavior and results were not independently reproduced during repository preparation. |

**Contents:** [Control architecture](#control-architecture) · [Project figures and experimental results](#project-figures-and-experimental-results) · [Project contents](#project-contents) · [Approach](#approach) · [Python supervisor](#python-supervisor) · [Arduino sketches](#arduino-sketches) · [Research data and code archive](#research-data-and-code-archive) · [Project team](#project-team) · [Status and reproducibility](#status-and-reproducibility)

**Related projects:** [nonlinear process control](https://github.com/AmirHajibeygi/Photobioreactor-Nonlinear-Control)

---

> **Python setup:** Install the project dependencies with `python -m pip install -r requirements.txt`. Versions are unpinned; see the setup and limitations below for external software and configuration.

This project investigates the control of a two-axis ball-and-plate system using conventional controllers, neural-network approximations, and a fuzzy supervisor. The experimental platform uses an Arduino, two servo motors, and a resistive touchscreen for position measurement. A Python program computes supervisory weights and communicates with the Arduino over a serial connection.

## Control architecture

![Schematic of the project control architecture](images/control_architecture.png)

*Simplified diagram of the software and hardware connections.*

## Project figures and experimental results

The project includes original figures illustrating the hardware, controller design, supervisory system, and experimental evaluation. See the [complete figure guide](figures/README.md) for all 17 figures and their explanations.

### Experimental platform

![Photograph of the ball-and-plate device](images/Figure_01.png)

The device uses a touchscreen to measure ball position, two servo motors to tilt the plate, and an Arduino for sensing and actuation. [View the original figure](figures/Figure_01.pdf).

### Fuzzy supervisor

![Architecture of the fuzzy supervisor](images/Figure_09.png)

The Python supervisor calculates controller weights from measured state information; the Arduino evaluates and blends the controller outputs. [View the original figure](figures/Figure_09.pdf).

### Blended-controller experiment

![Trajectory, position, fuzzy inputs, and controller weights](images/Figure_14.png)

This 60-second test displays the ball trajectory, position, fuzzy inputs, and controller weights. [View the original figure](figures/Figure_14.pdf).

### Position-error comparison

![Comparison of position error across controller runs](images/Figure_16.png)

This comparison shows error distributions and root-mean-square error for seven experimental runs after the first five seconds. The results apply to the displayed test conditions; differences in starting conditions should be considered when interpreting them. [View the original figure](figures/Figure_16.pdf).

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

## Research data and code archive

The project manuscript identifies the datasets and control codes as available in the [Zenodo research-data record](https://doi.org/10.5281/zenodo.25719576). This DOI identifies the data archive; it is not presented here as a journal-publication DOI.

## Project team

Amir Hajibeygi, Seyyed Erfan Hosseini, and Ehsan Vafa — Sharif University of Technology.

## Status and reproducibility

This repository organizes the supplied project files. The Python source was checked for syntax; the Arduino sketches, hardware communication, controller behavior, and experimental results have not been independently tested as part of this repository preparation.
