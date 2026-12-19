# WattFlow — Road Bike Power ⇄ Speed & Drafting Physics Calculator

[![Live App](https://img.shields.io/badge/Live%20App-wattflow.cc-ff6b6b?style=for-the-badge)](https://wattflow.cc/)
[![Languages](https://img.shields.io/badge/Languages-10-ffd23f?style=for-the-badge)](https://wattflow.cc/)
[![Free](https://img.shields.io/badge/Free-No%20Login-6bcb77?style=for-the-badge)](https://wattflow.cc/)

English | [简体中文](./README.zh-CN.md)

![WattFlow Road Bike Power and Speed Calculator](./assets/wattflow-preview.png)

> **Public documentation, cycling physics reference, benchmark tables, and community feedback repository for [WattFlow (wattflow.cc)](https://wattflow.cc/).**
>
> *Note: WattFlow (`wattflow.cc`) is a free road cycling aerodynamics, wattage, tire-pressure, and peloton drafting simulator. This repository hosts public documentation and issue tracking only.*

---

## 🌐 Try WattFlow Online (Free, No Account Required)

| Calculator | English | 简体中文 |
| :--- | :--- | :--- |
| **All-in-One Power ⇄ Speed Calculator** | [wattflow.cc](https://wattflow.cc/) | [wattflow.cc/zh-cn/](https://wattflow.cc/zh-cn/) |
| **Cycling Drafting & Peloton Power Calculator** | [wattflow.cc/cycling-drafting-calculator/](https://wattflow.cc/cycling-drafting-calculator/) | [中文版](https://wattflow.cc/zh-cn/cycling-drafting-calculator/) |
| **Road Bike Tire Pressure & Rolling Resistance** | [wattflow.cc/bike-tire-pressure-calculator/](https://wattflow.cc/bike-tire-pressure-calculator/) | [中文版](https://wattflow.cc/zh-cn/bike-tire-pressure-calculator/) |
| **Cycling CdA & Aerodynamic Drag Calculator** | [wattflow.cc/cycling-cda-calculator/](https://wattflow.cc/cycling-cda-calculator/) | [中文版](https://wattflow.cc/zh-cn/cycling-cda-calculator/) |
| **Climbing Power, W/kg & VAM Calculator** | [wattflow.cc/climbing-power-calculator/](https://wattflow.cc/climbing-power-calculator/) | [中文版](https://wattflow.cc/zh-cn/climbing-power-calculator/) |
| **Watts to Speed Chart (100W – 450W)** | [wattflow.cc/watts-to-speed/](https://wattflow.cc/watts-to-speed/) | [中文版](https://wattflow.cc/zh-cn/watts-to-speed/) |
| **Wind, Headwind & Crosswind Yaw Calculator** | [wattflow.cc/cycling-wind-calculator/](https://wattflow.cc/cycling-wind-calculator/) | [中文版](https://wattflow.cc/zh-cn/cycling-wind-calculator/) |
| **GPX Course Pacing & Iso-NP Split Planner** | [wattflow.cc/gpx-pacing-calculator/](https://wattflow.cc/gpx-pacing-calculator/) | [中文版](https://wattflow.cc/zh-cn/gpx-pacing-calculator/) |
| **3D Aero Yaw & Wind Tunnel Lab** | [wattflow.cc/aero-yaw-wind-tunnel/](https://wattflow.cc/aero-yaw-wind-tunnel/) | [中文版](https://wattflow.cc/zh-cn/aero-yaw-wind-tunnel/) |
| **Cycling Physics Lab (Aero vs Weight)** | [wattflow.cc/cycling-physics-lab/](https://wattflow.cc/cycling-physics-lab/) | [中文版](https://wattflow.cc/zh-cn/cycling-physics-lab/) |
| **250 m Velodrome & Hour Record Calculator** | [wattflow.cc/velodrome-hour-record-calculator/](https://wattflow.cc/velodrome-hour-record-calculator/) | [中文版](https://wattflow.cc/zh-cn/velodrome-hour-record-calculator/) |
| **Route Difficulty & Finish Time Calculator** | [wattflow.cc/cycling-route-difficulty-calculator/](https://wattflow.cc/cycling-route-difficulty-calculator/) | [中文版](https://wattflow.cc/zh-cn/cycling-route-difficulty-calculator/) |
| **8-Week Training Plan & PMC (CTL/ATL/TSB)** | [wattflow.cc/cycling-training-plan-builder/](https://wattflow.cc/cycling-training-plan-builder/) | [中文版](https://wattflow.cc/zh-cn/cycling-training-plan-builder/) |
| **3D AI Peloton Race Lab (14 Courses · Watch & Ride)** | [wattflow.cc/race-beta/](https://wattflow.cc/race-beta/) | [中文版](https://wattflow.cc/race-beta/?lang=zh-CN) |

**Available in 10 Languages**:
[English](https://wattflow.cc/) · [简体中文](https://wattflow.cc/zh-cn/) · [繁體中文](https://wattflow.cc/zh-tw/) · [日本語](https://wattflow.cc/ja/) · [한국어](https://wattflow.cc/ko/) · [Español](https://wattflow.cc/es/) · [Français](https://wattflow.cc/fr/) · [Deutsch](https://wattflow.cc/de/) · [Português](https://wattflow.cc/pt/) · [Русский](https://wattflow.cc/ru/)

---

## ✨ What Makes WattFlow Different

- **Field-Validated Cycling Physics**: Built on the **Martin et al. (1998)** steady-state road cycling power equation ($R^2 = 0.97$, SEE = 2.7 W) and 28 peer-reviewed cycling aerodynamics, rolling resistance, drivetrain, and drafting studies — including wet-road rolling & un-drafted spray drag.
- **Live Interactive 3D Rider, Wind Tunnel & Performance Labs**: Watch a 3D cyclist (and multi-rider pelotons / rotating pacelines) update in real time with your riding posture, helmet, frame, rim depth, wind direction, road surface, and weather — plus an interactive **3D Aero Wind-Tunnel Lab** (0°–20° yaw sweep & 105% rule check), **GPX Course Pacing Lab** (Iso-NP variable power optimizer with printable stem stickers), **Drivetrain Cadence & Tire Pressure Matrix**, **CP / W′ Curve Fitter & Race Fueling Planner**, **5-Experiment Physics Academy**, **250 m Indoor Velodrome Hour Record Lab**, **Route Difficulty Analyzer**, and **8-Week Banister PMC Training Plan Builder**.
- **Peloton, Paceline & Crosswind Echelon Drafting**: Simulates wake shelter in the apparent-wind frame — including echelon formation in crosswinds and riders pushed to the gutter.
- **Breakpoint Tire Pressure & 105% Wheel Rule**: Models casing hysteresis plus real-road vibration (impedance) losses above the breakpoint pressure, and checks rim/tire width against the Rule of 105.
- **Built-In 3D AI Peloton Race Lab (14 Original Courses `R1–R14`)**: Watch emergent 30-rider AI tactics or ride yourself (keyboard virtual power, Gamepad, or Web Bluetooth FTMS/CPS/CSC/HRS smart trainers & sensors with 0-RPM corner cutoff) across 14 multi-terrain courses — from Harborfront Crit, Gale Causeway crosswinds, and Oldstone cobbles to Nocturne Bay night crit, Mist Cedar Pass, Midnight Fjord Sun, Volcanic Caldera TT, Meridian 250 m banked timber velodrome, Patagonia Wind Steppe, and Dolomite Spires Queen Stage — featuring a 6-stage Mini Grand Tour (4 classification jerseys), 4-rider Squad Tactics & Voice DS, Career Garage, Daily Global Challenge, holographic Ghost Pacers, 10-language DS Team Radio, 14 structured `.ZWO`/`.MRC` ERG workouts, 5-beat Race Chronicles, Replay & Highlights, WCAG AA colorblind/high-contrast palettes, and `.FIT` / TCX / CSV telemetry export.
- **Free-Watt Tips, Shareable Setups & 10 Languages**: Instantly ranks which equipment or posture changes save the most watts, copies compact direct setup links, and supports 10 full languages plus Metric & US/Imperial units.

---

## ⚡ Quick Reference: Power ⇄ Speed & Drafting

Baseline rider: **175 cm / 70 kg**, **7.8 kg** road bike, **28 mm** race tires (5.5 bar), regular flat asphalt, sea level, 20 °C, zero wind.

### Power to Speed (150 W – 400 W)

| Power | Flat · Hoods | Flat · Drops | Flat · Aero Setup* | 5% Climb (VAM) |
| :--- | :--- | :--- | :--- | :--- |
| **150 W** | 30.7 km/h (19.1 mph) | 31.2 km/h | 32.9 km/h | 12.1 km/h (605 m/h) |
| **200 W** | 34.1 km/h (21.2 mph) | 34.7 km/h | 36.7 km/h | 15.6 km/h (781 m/h) |
| **250 W** | 37.1 km/h (23.0 mph) | 37.7 km/h | 39.8 km/h | 18.8 km/h (942 m/h) |
| **300 W** | 39.6 km/h (24.6 mph) | 40.3 km/h | 42.6 km/h | 21.8 km/h (1090 m/h) |
| **350 W** | 41.8 km/h (26.0 mph) | 42.6 km/h | 45.0 km/h | 24.5 km/h (1225 m/h) |
| **400 W** | 43.9 km/h (27.3 mph) | 44.6 km/h | 47.2 km/h | 27.0 km/h (1349 m/h) |

*\*Aero setup = forearms flat on hoods, aero road helmet, aero frame, 60 mm deep wheels.*

### Solo vs. Drafting Power Savings (0.5 m wheel gap)

| Speed | Solo (Hoods) | 2nd Wheel | 5-Rider Rotating | 20-Rider Peloton |
| :--- | :--- | :--- | :--- | :--- |
| **30 km/h** | 142 W | 102 W (−28%) | 104 W (−27%) | 61 W (−57%) |
| **35 km/h** | 214 W | 151 W (−29%) | 154 W (−28%) | 87 W (−59%) |
| **40 km/h** | 309 W | 215 W (−30%) | 219 W (−29%) | 119 W (−61%) |
| **45 km/h** | 429 W | 296 W (−31%) | 302 W (−30%) | 159 W (−63%) |

👉 See full charts (Climbing W/kg & VAM, Tire Pressure & Crr, CdA Setups, Wind & Crosswind Yaw, Iso-NP GPX Pacing, 0°–20° Wheel Yaw Sweeps, Aero vs Weight Crossover, 250 m Velodrome Hour Record, Route Difficulty Index, and 8-Week Banister PMC Training Plans) in **[docs/BENCHMARKS.md](./docs/BENCHMARKS.md)**.

---

## 📚 Public Documentation

- **[Physics Model & 28 Academic References](./docs/PHYSICS_MODEL.md)** — Core equations, air density, CdA scaling, rolling resistance & breakpoint pressure, drivetrain efficiency, drafting model, and complete bibliography.
- **[Cycling Physics Benchmark Tables](./docs/BENCHMARKS.md)** — Ready-to-cite reference tables computed directly from WattFlow.
- **Machine-Readable LLM Summaries**: [wattflow.cc/llms.txt](https://wattflow.cc/llms.txt) · [wattflow.cc/llms-full.txt](https://wattflow.cc/llms-full.txt)

---

## 💬 Feedback & Feature Requests

Have a physics paper suggestion, translation improvement, or feature idea?
Please open an issue in this repository using our [Bug Report](./.github/ISSUE_TEMPLATE/bug_report.md) or [Feature Request](./.github/ISSUE_TEMPLATE/feature_request.md) templates!

---

## 📄 License

The public documentation and reference tables in this repository are licensed under [CC BY 4.0](./LICENSE). The WattFlow web application at [wattflow.cc](https://wattflow.cc/) is free to use online; its application source code is proprietary and not published here.
