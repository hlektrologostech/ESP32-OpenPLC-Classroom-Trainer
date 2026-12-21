# ESP32 OpenPLC Classroom Trainer

A low-cost, plug-and-play educational PLC training board based on the **ESP32-WROOM (38-pin)**, designed specifically for classroom use with **OpenPLC**. Powered entirely via USB (no external power supplies required) and housed in a **100% 3D-printed protective enclosure**.

![image_56b0f196.jpg](Images\image_56b0f196.jpg)


## Features
- **Microcontroller:** ESP32-WROOM (38-pin DevKit)
- **Power Supply:** 5V via USB (3.3V logic, safe for students, no external PSU)
- **Digital Inputs (DI):** 5x Push Buttons
- **Digital Outputs (DO):** 5x Indicator LEDs
- **Analog Inputs (AI):** 3x Potentiometers + 1x LDR Light Sensor
- **Analog Output (AO):** 1x Buzzer (PWM)
- **Expansion:** 6–7x Spare GPIOs + 1x Spare I2C Header (accessible without opening the case)
- **Enclosure:** Custom 100% 3D-printed case

## Repository Str![OpenPLC_ESP32_v2_Case_v3.png](Images\OpenPLC_ESP32_v2_Case_v3.png)ucture
- `/Hardware` – EasyEDA schematic, PCB files, Gerber & BOM
- `/3D_Enclosure` – STL / STEP files for 3D printing the case
- `/OpenPLC_Exercises` – Sample OpenPLC Editor projects (Ladder, FBD, ST)
- `/Images` – Photos of the assembled trainer and pinout diagrams
![vlcsnap-00001.png](Images\vlcsnap-00001.png)
## OpenPLC Pinout Mapping
| I/O Type | OpenPLC Address | ESP32 GPIO | Component |
| :--- | :--- | :--- | :--- |
| Digital Inputs 1–5 | `%IX0.0` – `%IX0.4` | `[GPIO 32,33,25,2627]` | Push Buttons 1–5 |
| Digital Outputs 1–5 | `%QX0.0` – `%QX0.4` | `[GPIO 16,17,18,19,23]` | LEDs 1–5 |
| Analog Inputs 1–3 | `%IW0` – `%IW2` | `[GPIO 36,39,34]` | Potentiometers 1–3 |
| Analog Input 4 | `%IW3` | `[GPIO 35]` | LDR Sensor |
| Analog Output 1 | `%QW0` | `[GPIO 4 ]` | Buzzer (PWM) |
| I2C Expansion | j1 I2c | `GPIO 21 (SDA) / GPIO 22 (SCL)` | Spare I2C Header |

## Links
- **OSHWLab Project Page:** https://oshwlab.com/kessoglou/project_zqxhwkbu
- **YouTube Demo Video:** https://www.youtube.com/watch?v=iDKSmp7L6JA&t=4s
- **OpenPLC Editor:** https://autonomylogic.com/

## License
This project is licensed under **CC-BY-NC-SA 4.0** (or update to **CC-BY-SA 4.0** to match your OSHWLab selection).
