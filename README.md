# TinyML Motor Condition Monitoring

An embedded system that monitors an electric motor, detects whether it is running normally or abnormally, and displays the result on a dashboard. The planned system uses an STM32 with FreeRTOS to acquire sensor data and run a small machine-learning model, then sends the results over CAN to a BeagleBone Black running Embedded Linux.

This is my project for the CDAC PGCP-ESD course.

> **Status: design and project-focused learning in progress.**
> The main hardware direction has been selected, and I am currently learning the STM32 peripherals needed to bring the design up. The STM32 board is identified, and the sensor choices are working selections. The sensors and complete system have not yet been assembled or validated. This README will be updated as implementation progresses.

---

## What I am trying to build

A motor that is developing a problem can show early warning signs, such as increased vibration, rising temperature, or unusual current behaviour. I want to build a budget-conscious monitoring system that can detect these changes locally, without depending on an internet connection.

The planned data flow is:

1. Sensors measure motor vibration, current and temperature.
2. The STM32 acquires the sensor data and prepares it for processing.
3. A TinyML model running on the STM32 classifies the motor condition as **normal** or **abnormal**.
4. The STM32 sends the classification result and selected sensor data over a CAN bus.
5. The BeagleBone Black receives the CAN messages, stores the data and serves a web dashboard.

The first classification target is normal versus abnormal. Identifying a particular fault (such as bearing wear or imbalance) is a later possibility and will require suitable labelled training data.

## Planned architecture

![System block diagram](docs/images/system_block_diagram.jpeg)

```text
Motor
  ├── Vibration sensor (ADXL345)
  ├── Current sensor (SCT-013-030)
  └── Temperature sensor (PT100 + MAX31865)
             |
             v
     STM32F407VGT6
     - Sensor acquisition
     - Signal processing / feature extraction
     - FreeRTOS
     - TinyML inference
             |
          CAN bus
             |
             v
      BeagleBone Black
      - SocketCAN receiver
      - Data logging
      - Web dashboard
```

| Part | Planned responsibility |
|---|---|
| Sensors | Measure vibration, AC current and temperature |
| STM32F407VGT6 | Acquire sensor data, process signals, extract features and run the TinyML model |
| FreeRTOS | Organise acquisition, processing, inference and communication into tasks |
| CAN bus | Transfer measurements and motor-condition results to the gateway |
| BeagleBone Black | Receive CAN data, log it and host the dashboard |

## Hardware

These are the current working choices. They are design selections, not a claim that the complete hardware has already been purchased, connected or tested.

| Item | Current choice | Reason / status |
|---|---|---|
| Main controller | **STM32F407VGT6** (green STM32F407 board) | Selected as the main acquisition and processing controller |
| Vibration sensor | **GY-291 module with ADXL345** | Budget-friendly 3-axis accelerometer; supports SPI and I2C. Selected for vibration measurement |
| Current sensor | **YHDC SCT-013-030 (30 A / 1 V)** | Voltage-output, non-invasive AC current transformer. Provisional selection; confirm suitability against the motor's rated current |
| Temperature sensor | **3-wire PT100 + MAX31865** | Selected working combination for temperature measurement; MAX31865 communicates over SPI |
| CAN transceiver | **SN65HVD230** | Proposed transceiver for the CAN physical layer; final wiring and compatibility checks are still required |
| Gateway | **BeagleBone Black** | Selected Linux-side gateway; its DCAN interface needs an external CAN transceiver |

### STM32 board and clock

The selected controller is the STM32F407VGT6 on the green STM32 board.

- The board's physical oscillator/crystal is **16 MHz**.
- The STM32 clock tree can use the PLL to raise the system clock; the STM32F407 can run at up to **168 MHz** when configured correctly.
- The 16 MHz oscillator frequency and the configured system clock are different things. Peripheral clock frequencies are derived from the clock tree and must be checked when configuring SPI, timers, ADC and other peripherals.

### Sensor interface plan

| Sensor | STM32 interface | Notes |
|---|---|---|
| ADXL345 (GY-291) | SPI, planned on SPI1 | Planned SPI1 pins: PA5 (SCK), PA6 (MISO) and PA7 (MOSI); a separate GPIO pin is used for chip select |
| PT100 + MAX31865 | SPI | Requires its own chip-select signal. Bus sharing and final pin assignment will be confirmed during integration |
| SCT-013-030 | ADC | The sensor output needs an appropriate analogue conditioning/bias and protection circuit before connecting it to the STM32 ADC. It measures AC current |

The ADXL345 is the current budget choice. A higher-performance vibration sensor was considered, but is not the selected budget option.

## Current development progress

I am following a hardware-first learning path: understand the peripheral and its role in this project, then configure and test it on the STM32F407 before moving to the next part.

### Done / covered in learning

- STM32F407VGT6 board identification and project architecture
- STM32 clock tree and PLL fundamentals
- STM32CubeIDE project setup and `.ioc` configuration workflow
- GPIO configuration and basic LED control using the board's LED (PD12)
- Polling versus interrupt-driven operation
- GPIO interrupt and NVIC/ISR fundamentals

### Currently studying

- **SPI communication**, starting with the ADXL345 use case
- SPI signals, master configuration, clock polarity/phase, chip select and register communication
- How to read sensor data reliably and how data-ready/FIFO-based acquisition fits into the design

The SPI sensor driver and end-to-end sensor acquisition are **not implemented yet**. The current work is still at the learning and peripheral-study stage.

## Tools and technologies

- **Firmware:** Embedded C, STM32CubeIDE, STM32 HAL, GPIO, ADC, SPI, I2C, timers, DMA and interrupts
- **RTOS:** FreeRTOS (tasks, queues, semaphores and task coordination)
- **Signal processing / ML:** Python, feature extraction, TensorFlow, TensorFlow Lite Micro, CMSIS-NN and model quantization
- **Communication:** CAN, CAN transceivers and SocketCAN
- **Embedded Linux:** BeagleBone Black, Linux system programming and SQLite
- **Other:** Git, GitHub, GDB and Linux command line

## Roadmap

The order below reflects the current learning and implementation plan. A topic being listed here does not mean it has already been implemented.

- [x] **Phase 0A: Controller and basic setup.** Identify the STM32F407VGT6, understand its clock tree, set up the CubeIDE project and practise basic GPIO.
- [ ] **Phase 0B: Project-focused peripheral learning.** Complete SPI first, then cover the remaining required peripherals and acquisition techniques.
- [ ] **Phase 1: Sensor interfaces.** Bring up the ADXL345 over SPI, the PT100/MAX31865 interface, and the SCT-013-030 analogue input path. Verify readings and sampling behaviour.
- [ ] **Phase 2: Firmware and FreeRTOS.** Build reliable sensor-acquisition and processing tasks, with suitable synchronisation and buffering.
- [ ] **Phase 3: Signal processing and TinyML.** Collect representative data, extract useful features, train a small model and deploy it on the STM32.
- [ ] **Phase 4: CAN communication.** Configure the STM32 CAN peripheral and send sensor/condition data through the CAN transceiver.
- [ ] **Phase 5: Embedded Linux gateway.** Receive CAN data on the BeagleBone Black using SocketCAN, log it and build the dashboard.
- [ ] **Phase 6: Integration and testing.** Integrate the complete system and evaluate it under normal and abnormal motor conditions.

## How I will judge the result

- Sensor-reading stability, accuracy and achievable sampling rate
- Ability to capture useful vibration and current information
- Model accuracy, precision and recall using properly labelled test data
- Inference time and RAM/Flash usage on the STM32
- CAN communication reliability and latency
- Whether FreeRTOS tasks meet their timing requirements
- Whether the BeagleBone receives and logs data reliably

## Learning log

I will keep this table updated as each project-critical topic is studied and tested. “Studying” means the topic is being learned; it does not mean the driver or feature is complete.

| Topic | Status | Notes |
|---|---|---|
| STM32F407 board, clock tree and CubeIDE setup | Covered | Board identified as STM32F407VGT6; 16 MHz physical oscillator, PLL-based system clock |
| GPIO and basic interrupts | Covered | Basic GPIO/LED work, polling versus interrupts, NVIC and ISR fundamentals |
| SPI | In progress | Learning SPI for the ADXL345 and MAX31865; sensor driver not yet implemented |
| ADXL345 acquisition | Not started | Planned over SPI1 |
| PT100 + MAX31865 acquisition | Not started | SPI interface |
| SCT-013-030 analogue acquisition | Not started | ADC input conditioning and protection still need to be designed |
| Timers and sampling control | To study | Required for predictable sensor sampling |
| ADC and DMA | To study | Required for current measurement and efficient data acquisition |
| I2C and UART | To study | Cover as required by the final design and debugging workflow |
| FreeRTOS | Not started | Acquisition, processing, inference and communication tasks |
| Signal processing and feature extraction | Not started | To be selected based on collected sensor data |
| TinyML and TensorFlow Lite Micro | Not started | Model training, quantization and STM32 deployment |
| CAN and SocketCAN | Not started | STM32-to-BeagleBone communication |
| BeagleBone Black / Embedded Linux | Not started | CAN reception and data logging |
| Dashboard | Not started | Web-based display of measurements and motor condition |

## Planned repository layout

Folders will be added as the corresponding implementation and documentation become available.

```text
tinyml-motor-condition-monitoring/
├── README.md
├── firmware/        # STM32 firmware and peripheral drivers
├── ml/              # datasets, training scripts and model files
├── gateway/         # BeagleBone Black code and dashboard
├── hardware/        # circuit diagrams, pin maps and connection tables
└── docs/            # learning notes, diagrams and test results
```

## Scope notes

- Monitoring and classification should work **without internet**. Internet connectivity may be used for development or remote access to the dashboard, but it is not part of the real-time detection path.
- The first model target is normal versus abnormal operation. Specific fault diagnosis depends on collecting enough good, labelled data.
- The SCT-013-030 is an AC current transformer. Its suitability must be checked against the actual motor current, and its output must be conditioned before reaching the ADC.
- The sensor choices and CAN interface are subject to electrical checks and bench validation before final integration.
- An AI tool that explains faults or prepares maintenance reports may be considered as a future add-on, but it will remain outside the real-time detection path.

## Author

**shantanupaulzagade** (CDAC PGCP-ESD)  
GitHub: [shantanupaulzgde-crypto](https://github.com/shantanupaulzgde-crypto)

---

*This README is updated as the project moves forward.*
