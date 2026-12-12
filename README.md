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

**Available in 10 Languages**:
[English](https://wattflow.cc/) · [简体中文](https://wattflow.cc/zh-cn/) · [繁體中文](https://wattflow.cc/zh-tw/) · [日本語](https://wattflow.cc/ja/) · [한국어](https://wattflow.cc/ko/) · [Español](https://wattflow.cc/es/) · [Français](https://wattflow.cc/fr/) · [Deutsch](https://wattflow.cc/de/) · [Português](https://wattflow.cc/pt/) · [Русский](https://wattflow.cc/ru/)

---

## ✨ What Makes WattFlow Different

- **Field-Validated Cycling Physics**: Built on the **Martin et al. (1998)** steady-state road cycling power equation ($R^2 = 0.97$, SEE = 2.7 W) and 28 peer-reviewed cycling aerodynamics, rolling resistance, drivetrain, and drafting studies.
- **Live Interactive 3D Rider**: Watch a cartoon 3D cyclist (and multi-rider pelotons / rotating pacelines) update in real time with your riding posture, helmet, frame, rim depth, wind direction, road surface, and weather.
- **Peloton, Paceline & Crosswind Echelon Drafting**: Simulates wake shelter in the apparent-wind frame — including echelon formation in crosswinds and riders pushed to the gutter.
- **Breakpoint Tire Pressure & 105% Wheel Rule**: Models casing hysteresis plus real-road vibration (impedance) losses above the breakpoint pressure, and checks rim/tire width against the Rule of 105.
- **Free-Watt Tips & Shareable Setups**: Instantly shows which equipment or posture changes save the most watts and lets you copy a direct link to your exact setup.
- **Metric & US/Imperial Units**: Switch globally or customize individual quantities (km/h, mph, bar, psi, kg, lb, m, ft, kJ, kcal).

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
| **400 W** | 43.9 km/h (27.3 mph) | 44.6 km/h | 47.2 km/h | — |

*\*Aero setup = forearms flat on hoods, aero road helmet, aero frame, 60 mm deep wheels.*

### Solo vs. Drafting Power Savings (0.5 m wheel gap)

| Speed | Solo (Hoods) | 2nd Wheel | 5-Rider Rotating | 20-Rider Peloton |
| :--- | :--- | :--- | :--- | :--- |
| **30 km/h** | 142 W | 103 W (−27%) | 105 W (−26%) | 68 W (−52%) |
| **35 km/h** | 214 W | 152 W (−29%) | 156 W (−27%) | 97 W (−55%) |
| **40 km/h** | 309 W | 217 W (−30%) | 222 W (−28%) | 135 W (−56%) |
| **45 km/h** | 429 W | 298 W (−31%) | 306 W (−29%) | 181 W (−58%) |

👉 See full charts (Climbing W/kg & VAM, Tire Pressure & Crr, CdA Setups, Headwind Speed) in **[docs/BENCHMARKS.md](./docs/BENCHMARKS.md)**.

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
