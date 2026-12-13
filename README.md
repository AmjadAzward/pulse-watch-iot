<div align="center">

![Pulse Watch — Smart IoT Health Monitoring System, HNDSE 24.2F Group 03](assets/banner.svg)

[![Live on Vercel](https://img.shields.io/badge/Live_demo-Vercel-111827?style=for-the-badge&logo=vercel)](https://hndse-iot-watch.vercel.app/)
![ESP32](https://img.shields.io/badge/ESP32-08796A?style=for-the-badge&logo=espressif&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFB648?style=for-the-badge&logo=firebase&logoColor=222222)
![Android](https://img.shields.io/badge/Android-3856B8?style=for-the-badge&logo=android&logoColor=white)

**An ESP32 wearable prototype that records pulse, oxygen saturation, environmental readings and possible cough events.**

[Open dashboard](https://hndse-iot-watch.vercel.app/) · [Hardware](#hardware) · [Run locally](#run-locally) · [Coursework](#coursework)

</div>

## Dashboard

[![Pulse Watch dashboard showing an hour of sample heart rate readings and five sensor summaries](assets/dashboard.png)](https://hndse-iot-watch.vercel.app/)

Choose 15, 30 or 60 minutes to compare the heart rate trend, range and cough count. The public demo uses **simulated readings** and has no connection to the watch or Firebase.

## Hardware

The [ESP32 firmware](Codes/Full%20Implementation/Smart_Watch.ino) writes timestamped readings to `/sensorData` and records possible coughs separately under `/coughEvents` in Firebase Realtime Database.

| Input | What the prototype records |
| --- | --- |
| MAX30105 | Estimated heart rate and blood oxygen saturation |
| AHTX0 | Ambient temperature and relative humidity |
| Air quality sensor | Analog signal scaled to 0–100%, without AQI calibration |
| Sound and tilt sensors | Possible cough events detected by the firmware |

[Prototype photo](Images/01.jpg) · [Circuit diagram](Circuit%20Diagram.png) · [Bill of materials](Bill%20of%20Materials.xlsx)

## Run locally

- **Dashboard** — Run `python3 -m http.server 8000 --directory web` from the repository root and open [localhost:8000](http://localhost:8000). Vercel serves the same `web/` directory without a build step.
- **Android** — Open [Mobile App](Mobile%20App/) in Android Studio, sync Gradle and run on an emulator or Android device.
- **Watch** — Open the firmware in Arduino IDE with ESP32 board support. Install Firebase ESP Client, SparkFun MAX3010x and Adafruit AHTX0. Configure your own Wi-Fi and Firebase credentials locally before uploading. Keep credentials out of Git.

## Coursework

[Project report](Report%20.pdf) · [Presentation](Internet%20of%20Things.pptx) · [Sensor tests](Codes/) · [System design](System.drawio) · [Mobile design](Mobile.drawio)
