# TinyML Motor Condition Monitoring

An embedded system that watches an electric motor, figures out on its own whether it is running normally, and shows the result on a dashboard. The plan is to use an STM32 running FreeRTOS to read the sensors and run a small machine learning model, then send the result over CAN to a BeagleBone Black running Embedded Linux.

This is my project for the CDAC PGCP-ESD course.

> **Status: planning and learning phase.**
> I have not started building yet. Right now I am studying the topics this project needs and finalising the design. This README grows as I learn and build, so some sections below are still empty on purpose.

---

## What I am trying to build

A motor that is about to fail usually gives early signs, like extra vibration, rising temperature or an odd current draw. I want to catch those signs with a small, cheap device that works without internet.

The idea in short:

1. Sensors measure vibration, current and temperature of a motor.
2. An STM32 board reads them, cleans up the signals and pulls out useful features.
3. A TinyML model on the STM32 decides if the motor looks **normal** or **abnormal**.
4. The result and the sensor values go over a CAN bus to a BeagleBone Black.
5. The BeagleBone stores the data and shows it on a web dashboard.

At first the model will only separate normal from abnormal. Naming the exact fault (bearing wear, imbalance and so on) needs properly labelled data, so that is a later step, if it is possible at all.

## Planned architecture

![System block diagram](docs/images/system_block_diagram.jpeg)

```
Motor -> Sensors -> STM32 + FreeRTOS -> TinyML model -> CAN bus -> BeagleBone Black -> Dashboard
```

| Part | What it will do |
|---|---|
| Motor and sensors | Vibration (accelerometer), current (Hall effect or CT), temperature (DS18B20 or LM35) |
| STM32 | Read sensors, preprocess signals, extract features, run the model |
| FreeRTOS | Split the work into tasks: sensor reading, data processing, inference, CAN sending |
| CAN bus | Carry results from the STM32 to the Linux board |
| BeagleBone Black | Receive CAN data, log it, run the dashboard |

## Hardware

Nothing is final yet. I still need to check what is available and what works well together.

| Item | Choice |
|---|---|
| STM32 board | To be decided |
| Vibration sensor | To be decided |
| Current sensor | To be decided |
| Temperature sensor | To be decided |
| CAN transceivers | To be decided (MCP2515 or TJA1050 are the options I am looking at) |
| Gateway | BeagleBone Black |

I will fill this table in once I have picked parts and confirmed they are compatible.

## Tools and technologies

- **Firmware:** Embedded C, STM32CubeIDE, GPIO, ADC, I2C, SPI, DMA, interrupts
- **RTOS:** FreeRTOS (tasks, queues, semaphores)
- **Machine learning:** Python, TensorFlow, TensorFlow Lite Micro, CMSIS-NN, model quantization
- **Communication:** CAN, SocketCAN
- **Embedded Linux:** BeagleBone Black, Linux system programming, SQLite
- **Other:** Git, GitHub, GDB, Linux command line

## Roadmap

I am going to build and test each part on its own before putting them together.

- [ ] **Phase 0: Learning and design** (current)
- [ ] **Phase 1: Sensors.** Pick sensors, connect them to the STM32, check the readings make sense
- [ ] **Phase 2: Firmware and FreeRTOS.** Sensor reading tasks and a basic signal processing step
- [ ] **Phase 3: TinyML.** Collect data, extract features, train a small model, run it on the STM32
- [ ] **Phase 4: CAN.** Send data between the STM32 and the BeagleBone
- [ ] **Phase 5: Embedded Linux.** Receive CAN data, log it, build the dashboard
- [ ] **Phase 6: Integration and testing.** Put everything together and test normal and abnormal cases

## How I will judge the result

- How reliable the sensor readings are, and the sampling rate I can reach
- Model accuracy, precision and recall
- Inference time and how much RAM and Flash the model uses on the STM32
- CAN reliability and delay
- Whether the FreeRTOS tasks keep up in real time
- Whether the Linux side receives and logs data without losses

## Learning log

I will keep short notes here as I learn each topic and link to the longer notes in `docs/notes/`.

| Topic | Status | Notes |
|---|---|---|
| STM32 basics and CubeIDE | Not started | |
| ADC, I2C, SPI | Not started | |
| FreeRTOS | Not started | |
| Signal processing and feature extraction | Not started | |
| TinyML and TensorFlow Lite Micro | Not started | |
| CAN protocol | Not started | |
| Embedded Linux and SocketCAN | Not started | |
| Dashboard (Flask or Node.js) | Not started | |

## Planned repository layout

This is how I expect the repo to look later. Folders will be added only when there is something to put in them.

```
tinyml-motor-condition-monitoring/
├── README.md
├── firmware/        # STM32 code
├── ml/              # data, training scripts, model files
├── gateway/         # BeagleBone code and dashboard
├── hardware/        # circuit diagrams and connection tables
└── docs/            # notes, images, test results
```

## Scope notes

- The monitoring and classification have to work **without internet**.
- Specific fault diagnosis depends on getting good labelled data, so I am starting with normal vs abnormal only.
- An AI tool that explains faults or writes maintenance reports might be an add-on someday, but it would stay out of the real-time detection path.

## Author

**shantanupaulzagade** (CDAC PGCP-ESD)
GitHub: [shantanupaulzgde-crypto](https://github.com/shantanupaulzgde-crypto)

---

*This README is updated as the project moves forward.*
