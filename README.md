# Kevin Alfiqih

## Senior Robotics R&D Engineer and Trainer, Arduino and ESP32 systems

I turn rough hardware ideas into working embedded prototypes: wiring, power, firmware, sensor calibration, dashboards, and documentation another builder can follow. My work sits where embedded engineering meets teaching, so systems I build have to survive real users, unstable power, noisy sensors, and WiFi that disappears at the worst moment.

**Based in Indonesia, working remote. Open to freelance and contract work in:**

- Embedded firmware for ESP32 and Arduino, sensors, actuators, displays, and IoT dashboards
- IoT prototyping, from proof of concept to competition ready device
- AI training and evaluation for embedded firmware, including task design and code review for Arduino and ESP32
- Robotics mentoring, technical curriculum, and project based learning programs
- Technical content and engineering explainers for hardware products

## Proof, not promises

- Mentor at **I-Rotation Malaysia 2026**: NUTRIVA took **1st Place, Original Best Idea**, FITALIS took **2nd Place, Best Future Technology**
- **Gold Medal**, World Youth Invention and Innovation Award 2024
- **Gold Medal**, Jakarta International Science Fair 2025
- **Silver Medal**, Jakarta National Science Fair
- **Third Place**, Taruna Bangsa Robotic Competition
- Robotics mentoring across elementary, junior high, and Islamic boarding schools in Indonesia, including MIN 11, MIN 21, MIN 18, MI Alfalah, SDIT Al Barkah, Pesantren Ummul Quro, and SMP Al Azhar Syifa Budi Cibinong

## Featured projects

### [FITALIS: Smart Medicine Monitoring Box](https://github.com/kevinjago2412/fitalis-firmware)

ESP32 medicine reminder and monitoring system. ST7735S TFT interface, interrupt driven buttons, medicine schedules and stock tracking with NVS persistence, MAX30102 heart rate and SpO2 sensing, NEO-6M GPS location sharing, local web dashboard, Telegram control, and an optional AI assistant.

**Result:** 2nd Place, Best Future Technology, I-Rotation Malaysia 2026. Firmware, wiring table, configuration guide, and honest limitations are documented in the repo.

### [TROPICHILIBOT](https://github.com/kevinjago2412/tropichilibot)

Three-ESP32 agrobot and smart greenhouse for curly chili cultivation in a hot tropical region. Bluetooth controlled mecanum robot with a servo lowered soil probe, DHT11 and soil moisture telemetry over MQTT to Adafruit IO, and a relay executor for drip irrigation and ventilation fans on a solar charged battery system.

**My role:** mentor and system architect for Tim ROMAP, MAN 4 Tasikmalaya. All three firmware units and prototype photos are in the repo.

### [NUTRIVA](https://github.com/kevinjago2412/nutriva)

AI Nutrition Virtual Assistant: ESP32 smart scale that weighs a meal category by category and calculates calories, carbohydrate, protein, fat, and fiber from a MicroSD JSON food database, with sequential auto calibration, median filtering, TFT interface, and optional LLM assessment. Mentored student team, **1st Place, Original Best Idea, I-Rotation Malaysia 2026.**

### [VanaBoat](https://github.com/kevinjago2412/VanaBoat)

ESP32 robotic boat prototype for vannamei shrimp ponds: web based remote control, dual motor drive with smooth acceleration, and GPS position reporting. Water quality sensing and automatic feeding are the next documented milestones.

### In preparation

- **MBGROW**: smart bokashi composting system that turns leftover school meal waste into garden soil, built around a 10 L airtight bucket, a separate weighing station, and a flat soil factory tray.

## What I can build for you

| Need | What you get |
| --- | --- |
| A working ESP32 or Arduino prototype | Firmware, wiring diagram, pin map, power notes, and upload instructions |
| Sensor data you can trust | Calibration flow, filtering, stability checks, and documented error limits |
| A device non engineers can operate | Physical buttons, local dashboard, clear states, and recovery from WiFi loss |
| Remote monitoring and control | MQTT, Telegram, or web dashboard, with credentials kept out of the code |
| A team that can build it themselves | Mentoring, curriculum, and project based sessions for students or junior engineers |
| Embedded expertise for AI training | Realistic firmware tasks, reference solutions, and failure mode review grounded in hardware |

## Technical stack

| Area | Tools and experience |
| --- | --- |
| Microcontrollers | ESP32, ESP32-C3, ESP32-S3, Arduino Uno, Arduino Nano |
| Firmware | Embedded C/C++, Arduino framework, PlatformIO, Python |
| Interfaces | I2C, SPI, UART, PWM, ADC, GPIO interrupts |
| Sensors | HX711, MAX30102, NEO-6M GPS, HC-SR04, DHT11, TCRT5000, soil moisture, pH, TDS, EC, INA219 |
| Displays and storage | SSD1306 OLED, ILI9341 TFT, ST7735S TFT, MicroSD, NVS flash |
| Actuators and power | DC motors, L298N, L293D, TB6612FNG, MG996R and SG90 servos, LM2596, XL4015, LiPo and 18650 systems |
| Connectivity | WiFi station and access point modes, MQTT, Bluetooth Classic, local web dashboards, Telegram bots, NTP, HTTP APIs |
| Teaching | Project based robotics, competition mentoring, curriculum design, technical explanation for beginners |

## How I work

- Prototype first, then document what the hardware actually proved
- Separate verified behavior from planned features, in code and in writing
- Keep secrets out of repositories, always placeholders in public code
- Design for failure: power drops, sensor noise, button bounce, network loss
- Explain systems so students, clients, and other engineers can maintain them

## Currently

- Publishing my ESP32 project archive as documented GitHub repositories
- Exploring AI training and evaluation work for embedded firmware
- Building engineering explainer content through ARES MEDIA
- Expanding practical robotics education across Indonesia

If you are hiring for embedded prototyping, IoT firmware, robotics mentoring, or AI training in embedded systems, start with FITALIS and TROPICHILIBOT above. The code, wiring, and limitations are all public.
