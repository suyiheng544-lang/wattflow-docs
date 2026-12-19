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

---

## 7. Variable Iso-NP Course Pacing vs. Constant Power (250 W NP)

Interactive tool: [wattflow.cc/gpx-pacing-calculator/](https://wattflow.cc/gpx-pacing-calculator/)

Every scenario below holds an identical **250.0 W Normalized Power** ($P^4$-weighted physiological cost) for a 70 kg rider on hoods:

| Course Scenario (250 W NP) | Steady 250 W | Optimal Iso-NP | Target Power Range | Free Time Saved |
| :--- | :--- | :--- | :--- | :--- |
| **40 km Flat Calm TT** | 64.8 min | 64.8 min | 250–250 W | 0 s |
| **40 km Out-and-Back (20 km/h wind)** | 70.5 min | 70.2 min | 223–261 W | **−17 s** |
| **25 km Rolling Hills (±4%)** | 48.7 min | 47.6 min | 172–269 W | **−65 s** |
| **22 km Punchy Ridge (+8% / −4.5%)** | 50.1 min | 48.8 min | 149–285 W | **−74 s** |
| **35 km Valley + 7% Climb + Descent** | 78.8 min | 77.2 min | 142–283 W | **−95 s** |

---

## 8. Wheel Depth & 105% Rule Across 0°–20° Apparent Yaw (40 km/h)

Interactive tool: [wattflow.cc/aero-yaw-wind-tunnel/](https://wattflow.cc/aero-yaw-wind-tunnel/)

Effective $\mathrm{CdA}(\beta)$ and required wattage at 40 km/h ground speed (70 kg rider, hoods, 90° crosswind scaled to exact apparent yaw):

| Wheel / Tire Pairing | 105% Ratio | 0° Yaw | 10° Yaw | 15° Yaw | 20° Yaw |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **30 mm Climber (28 ext / 28c)** | 0.96 | 0.330 (313 W) | 0.329 (316 W) | 0.330 (323 W) | 0.332 (333 W) |
| **50 mm All-Round (30 ext / 28c)** | 1.00 | 0.323 (307 W) | 0.318 (307 W) | 0.318 (313 W) | 0.321 (323 W) |
| **65 mm Narrow (24 ext / 28c)** | 0.87 | 0.324 (308 W) | 0.318 (307 W) | 0.318 (312 W) | 0.321 (322 W) |
| **65 mm Wide (32 ext / 28c)** | 1.04 | 0.319 (304 W) | 0.313 (302 W) | 0.313 (308 W) | 0.316 (318 W) |
| **65 mm Aero-Matched (30 ext / 25c)** | 1.11 ✓ | 0.318 (304 W) | 0.311 (302 W) | **0.311 (307 W)** | 0.314 (317 W) |
| **80 mm TT Deep (30 ext / 25c)** | 1.11 ✓ | 0.316 (302 W) | 0.309 (300 W) | **0.308 (305 W)** | 0.311 (315 W) |

*Note: Pairing a 28 mm tire with an older narrow 24 mm 65 mm rim (ratio 0.87) loses 4–5 W compared with a wide modern rim, erasing the depth gain over a wide 50 mm wheelset.*

---

## 9. Weight (−1.0 kg) vs. Aero (−0.021 m² CdA) Crossover per 10 km

Interactive tool: [wattflow.cc/cycling-physics-lab/](https://wattflow.cc/cycling-physics-lab/)

Compares dropping bike weight from 7.8 kg to 6.8 kg against an aero upgrade package (aero frame + aero helmet + 65 mm wide rims + overshoes) for a 70 kg rider:

| Grade (10 km) | Base @ 250 W | 250 W · −1 kg | 250 W · Aero | 350 W · −1 kg | 350 W · Aero |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **0%** | 37.1 km/h | −0.5 s | **−20.3 s (Aero)** | −0.4 s | **−18.2 s (Aero)** |
| **2%** | 28.7 km/h | −5.3 s | **−18.3 s (Aero)** | −3.4 s | **−17.0 s (Aero)** |
| **4%** | 21.6 km/h | −13.1 s | **−13.7 s (Aero)** | −8.4 s | **−14.2 s (Aero)** |
| **6%** | 16.6 km/h | **−22.2 s (Weight)** | −9.2 s | **−14.6 s (Weight)** | −10.6 s |
| **8%** | 13.1 km/h | **−31.2 s (Weight)** | −6.1 s | **−21.1 s (Weight)** | −7.7 s |
| **10%** | 10.8 km/h | **−39.8 s (Weight)** | −4.2 s | **−27.5 s (Weight)** | −5.5 s |

*Crossover grade: **~4.1%** at 250 W, rising to **~5.2%** at 350 W because aerodynamic drag scales with $v^3$.*

---

## 10. 250 m Indoor Velodrome Hour Record: Sea Level (0 m) vs. Highland (1,850 m)

Interactive tool: [wattflow.cc/velodrome-hour-record-calculator/](https://wattflow.cc/velodrome-hour-record-calculator/)

Aero track TT setup ($\mathrm{CdA} = 0.240\text{ m}^2$, smooth indoor surface, 25 °C, 40% RH, zero wind) with optimal 14T fixed gear targeting 100 rpm cadence:

| Hour Power | Sea Level 0 m (250 m Lap) | Highland 1,850 m (250 m Lap) | Altitude Gain | Fixed Gear @ 100 rpm |
| :--- | :--- | :--- | :--- | :--- |
| **280 W** | 43.33 km (20.77 s) | **46.58 km** (19.32 s) | **+3.25 km** | 52×14 (100″) |
| **320 W** | 45.43 km (19.81 s) | **48.85 km** (18.42 s) | **+3.42 km** | 54×14 (103″) |
| **360 W** | 47.36 km (19.00 s) | **50.93 km** (17.67 s) | **+3.57 km** | 57×14 (109″) |
| **400 W** | 49.15 km (18.31 s) | **52.86 km** (17.03 s) | **+3.71 km** | 59×14 (113″) |
| **440 W** | 50.82 km (17.71 s) | **54.67 km** (16.46 s) | **+3.85 km** | 61×14 (117″) |
| **480 W** | 52.39 km (17.18 s) | **56.36 km** (15.97 s) | **+3.97 km** | 63×14 (121″) |

---

## 11. Route Difficulty Index & Multi-W/kg Finish Times (70 kg Rider)

Interactive tool: [wattflow.cc/cycling-route-difficulty-calculator/](https://wattflow.cc/cycling-route-difficulty-calculator/)

Computed for a 70 kg rider on a 7.8 kg bike (hoods, zero wind) across distance, elevation gain, mean altitude air density, and surface roughness, with total mechanical work (kJ) shown at 4.0 W/kg (280 W):

| Route Archetype | Difficulty Index (Cat) | 3.0 W/kg (210 W) | 4.0 W/kg (280 W) | 5.0 W/kg (350 W) | Work @ 4.0 W/kg |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Flat Harbor Crit (26 km / +120 m)** | **14/100** (Flat) | 48m | **42m** | 39m | 713 kJ |
| **Coastal Rolling Classic (48 km / +640 m)** | **42/100** (Cat 3) | 1h 39m | **1h 26m** | 1h 17m | 1,443 kJ |
| **Rough Cobble Sectors (46 km / +420 m)** | **47/100** (Cat 3 Rough) | 1h 31m | **1h 20m** | 1h 12m | 1,343 kJ |
| **High-Desert Cat 1 (38 km / +945 m, 1,200 m alt)** | **59/100** (Cat 1) | 1h 32m | **1h 17m** | 1h 07m | 1,287 kJ |
| **Alpine Summit Finish (44 km / +1,280 m, 1,500 m alt)** | **79/100** (HC) | 1h 53m | **1h 33m** | 1h 21m | 1,565 kJ |
| **Twin-Pass Spire Epic (48 km / +1,540 m, 1,750 m alt)** | **95/100** (HC+) | 2h 09m | **1h 45m** | 1h 31m | 1,769 kJ |

---

## 12. 8-Week Banister PMC Cycling Training Templates (CTL / ATL / TSB)

Interactive tool: [wattflow.cc/cycling-training-plan-builder/](https://wattflow.cc/cycling-training-plan-builder/)

Solved daily with Banister's exponential impulse-response equations ($\tau_{\text{CTL}} = 42\text{ d}$, $\tau_{\text{ATL}} = 7\text{ d}$, $\mathrm{TSB} = \mathrm{CTL} - \mathrm{ATL}$) starting from $\mathrm{CTL} = 40 / \mathrm{ATL} = 40$ across a 3:1 load-recovery progression and a 7-day final race taper:

| 8-Week Template (Start CTL 40) | Peak Weekly TSS | Peak CTL | Min Build TSB | Race-Day CTL / TSB |
| :--- | :--- | :--- | :--- | :--- |
| **Aerobic Base Builder (5 h/wk)** | 410 TSS | **47** | −15 | **43 (+8 Fresh)** |
| **Gran Fondo Endurance (7 h/wk)** | 540 TSS | **57** | −23 | **53 (+7 Fresh)** |
| **Alpine Climbing Block (8 h/wk)** | 610 TSS | **63** | −28 | **59 (+7 Fresh)** |
| **Criterium & VO2 Peak (9 h/wk)** | 660 TSS | **67** | −31 | **63 (+7 Fresh)** |
| **Time Trial / Hour Peak (10 h/wk)** | 720 TSS | **72** | −35 | **67 (+7 Fresh)** |
