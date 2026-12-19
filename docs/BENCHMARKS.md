# Cycling Physics Reference Benchmarks (WattFlow)

All tables below are computed directly with [WattFlow](https://wattflow.cc/) using the following baseline setup unless noted:
- **Rider**: 175 cm / 70 kg, race-fit jersey, vented helmet, hands on the hoods
- **Bike**: 7.8 kg climbing road bike, 45 mm rims (28 mm external), 28 mm race tires at 5.5 bar, clean lubricated chain ($\eta = 97.6\%$), 1 bottle
- **Environment**: Regular flat asphalt, sea level (0 m), 20 °C, 50% RH, zero wind

---

## 1. Watts to Speed Chart (100 W – 450 W)

Interactive tool: [wattflow.cc/watts-to-speed/](https://wattflow.cc/watts-to-speed/)

| Power | Flat · Hoods | Flat · Drops | Flat · Aero Setup* | 15 km/h Headwind (Hoods) |
| :--- | :--- | :--- | :--- | :--- |
| **100 W** | 26.2 km/h (16.3 mph) | 26.7 km/h | 28.1 km/h | 18.1 km/h |
| **150 W** | 30.7 km/h (19.1 mph) | 31.2 km/h | 32.9 km/h | 22.2 km/h |
| **200 W** | 34.1 km/h (21.2 mph) | 34.7 km/h | 36.7 km/h | 25.4 km/h |
| **250 W** | 37.1 km/h (23.0 mph) | 37.7 km/h | 39.8 km/h | 28.2 km/h |
| **300 W** | 39.6 km/h (24.6 mph) | 40.3 km/h | 42.6 km/h | 30.7 km/h |
| **350 W** | 41.8 km/h (26.0 mph) | 42.6 km/h | 45.0 km/h | 32.8 km/h |
| **400 W** | 43.9 km/h (27.3 mph) | 44.6 km/h | 47.2 km/h | 34.8 km/h |
| **450 W** | 45.8 km/h (28.4 mph) | 46.6 km/h | 49.2 km/h | 36.6 km/h |

*\*Aero setup = forearms flat on hoods, aero road helmet, aero frame, 60 mm deep wheels.*

---

## 2. Drafting & Peloton Power Savings (0.5 m Wheel Gap)

Interactive tool: [wattflow.cc/cycling-drafting-calculator/](https://wattflow.cc/cycling-drafting-calculator/)

| Speed | Solo (Hoods) | 2nd Wheel | 5-Rider Rotating | 20-Rider Peloton |
| :--- | :--- | :--- | :--- | :--- |
| **30 km/h** | 142 W | 102 W (−28%) | 104 W (−27%) | 61 W (−57%) |
| **35 km/h** | 214 W | 151 W (−29%) | 154 W (−28%) | 87 W (−59%) |
| **40 km/h** | 309 W | 215 W (−30%) | 219 W (−29%) | 119 W (−61%) |
| **45 km/h** | 429 W | 296 W (−31%) | 302 W (−30%) | 159 W (−63%) |

---

## 3. Climbing Speed & VAM by W/kg (70 kg Rider + 7.8 kg Bike)

Interactive tool: [wattflow.cc/climbing-power-calculator/](https://wattflow.cc/climbing-power-calculator/)

| W/kg (Power) | 5% Grade (VAM) | 8% Grade (VAM) | 10% Grade (VAM) |
| :--- | :--- | :--- | :--- |
| **2.5 W/kg (175 W)** | 13.9 km/h (695 m/h) | 9.4 km/h (750 m/h) | 7.7 km/h (765 m/h) |
| **3.0 W/kg (210 W)** | 16.3 km/h (814 m/h) | 11.2 km/h (893 m/h) | 9.1 km/h (914 m/h) |
| **3.5 W/kg (245 W)** | 18.5 km/h (927 m/h) | 12.9 km/h (1032 m/h) | 10.6 km/h (1061 m/h) |
| **4.0 W/kg (280 W)** | 20.6 km/h (1032 m/h) | 14.6 km/h (1168 m/h) | 12.1 km/h (1206 m/h) |
| **4.5 W/kg (315 W)** | 22.6 km/h (1131 m/h) | 16.2 km/h (1300 m/h) | 13.5 km/h (1348 m/h) |
| **5.0 W/kg (350 W)** | 24.5 km/h (1225 m/h) | 17.8 km/h (1427 m/h) | 14.9 km/h (1487 m/h) |

---

## 4. Recommended Tire Pressure & Over-Inflation Penalty (78 kg System, 35 km/h)

Interactive tool: [wattflow.cc/bike-tire-pressure-calculator/](https://wattflow.cc/bike-tire-pressure-calculator/)

| Tire / Rim | Surface | Recommended Pressure | Breakpoint | Crr @ Optimal | +2 bar Over-Inflation Penalty |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **25 mm / 26 mm** | Fresh asphalt | 8.2 bar (119 psi) | 7.9 bar | 0.0027 | +0 W |
| **28 mm / 28 mm** | Fresh asphalt | 7.4 bar (107 psi) | 7.1 bar | 0.0028 | +1 W |
| **28 mm / 28 mm** | Regular asphalt | 6.3 bar (91 psi) | 6.1 bar | 0.0035 | +6 W |
| **30 mm / 30 mm** | Regular asphalt | 5.9 bar (86 psi) | 5.8 bar | 0.0036 | +7 W |
| **32 mm / 30 mm** | Rough chip seal | 4.5 bar (65 psi) | 4.4 bar | 0.0052 | +19 W |
| **32 mm / 30 mm** | Cobblestones | 3.2 bar (46 psi) | 3.2 bar | 0.0101 | +104 W |

---

## 5. Typical Road Cycling CdA Setups (175 cm / 70 kg)

Interactive tool: [wattflow.cc/cycling-cda-calculator/](https://wattflow.cc/cycling-cda-calculator/)

| Setup | CdA (m²) | Power @ 40 km/h | Speed @ 250 W |
| :--- | :--- | :--- | :--- |
| Upright tops + casual kit + 25 mm rims | **0.436 m²** | 402 W | 33.8 km/h |
| Standard hoods + race kit + 35 mm rims | **0.328 m²** | 311 W | 37.0 km/h |
| Standard drops + race kit + 45 mm rims | **0.308 m²** | 295 W | 37.7 km/h |
| Aero hoods + aero helmet/frame + 60 mm rims | **0.258 m²** | 252 W | 39.9 km/h |
| Aero hoods + TT helmet + aero frame + 65 mm + overshoes + 36 cm bar | **0.245 m²** | 241 W | 40.6 km/h |

---

## 6. Headwind, Crosswind & Yaw Angle Impact (Flat Asphalt)

Interactive tool: [wattflow.cc/cycling-wind-calculator/](https://wattflow.cc/cycling-wind-calculator/)

| Wind Condition | Speed @ 200 W | Speed @ 300 W | Power @ 35 km/h | Yaw @ 35 km/h | 65 mm vs 45 mm Rim |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Calm (0 km/h)** | 34.1 km/h | 39.6 km/h | 214 W | 0.0° | −3 W |
| **10 km/h Headwind (0°)** | 28.2 km/h | 33.5 km/h | 334 W | 0.0° | −4 W |
| **20 km/h Headwind (0°)** | 22.9 km/h | 28.0 km/h | 484 W | 0.0° | −6 W |
| **30 km/h Headwind (0°)** | 18.4 km/h | 23.2 km/h | 663 W | 0.0° | −9 W |
| **20 km/h Cross-Head (45°)** | 25.3 km/h | 30.6 km/h | 403 W | 16.1° | −9 W |
| **20 km/h Crosswind (90°)** | 32.1 km/h | 37.8 km/h | 247 W | 29.7° | −3 W |
| **20 km/h Tailwind (180°)** | 47.8 km/h | 53.3 km/h | 64 W | 0.0° | 0 W |

*Note: On a 40 km out-and-back ride at steady 200 W in a 20 km/h wind (22.9 km/h headwind leg + 47.8 km/h tailwind leg), harmonic average speed drops to **31.0 km/h** — 3.1 km/h slower than calm air.*
