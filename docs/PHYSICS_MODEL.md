# WattFlow Cycling Physics Model & References

Live calculator: [https://wattflow.cc/](https://wattflow.cc/)

---

## 1. Core Steady-State Power Equation

WattFlow uses the field-validated road-cycling power model of **Martin et al. (1998)** ($R^2 = 0.97$, standard error of estimate = 2.7 W). Under steady-state constant-speed riding on a uniform gradient $\theta = \arctan(\text{elevation gain} / \text{distance})$, the acceleration term is zero:

$$
P = \frac{\frac{1}{2} \rho \cdot \mathrm{CdA}(\beta) \cdot f_{\text{draft}} \cdot |V_a| \cdot V_{a\parallel} \cdot v + C_{rr} \cdot m \cdot g \cdot \cos\theta \cdot v + m \cdot g \cdot \sin\theta \cdot v + P_{\text{bearing}}}{\eta}
$$

Where:
- $v$: Ground speed (m/s)
- $V_{a\parallel} = v + w \cos\phi$: Head-on wind component (m/s), where $\phi = 0^\circ$ is a pure headwind
- $|V_a|$ and $\beta$: Resultant apparent wind speed and yaw angle
- $\rho$: Humid air density (kg/m³), computed from International Standard Atmosphere pressure at mean route altitude and saturation vapour pressure via the Tetens formula
- $\mathrm{CdA}(\beta)$: Effective aerodynamic drag area (m²) with yaw-angle sail correction
- $f_{\text{draft}}$: Aerodynamic wake shelter factor ($1.0$ solo; down to $0.25\text{–}0.40$ deep inside a peloton)
- $C_{rr}$: Rolling resistance coefficient including casing hysteresis, surface roughness, temperature, and impedance vibration loss above breakpoint pressure
- $P_{\text{bearing}} = v (91 + 8.7 v) \times 10^{-3}\text{ W}$: Wheel-bearing friction (Martin et al. 1998)
- $\eta$: Drivetrain efficiency (good: 97.6%, fair: 95.8%, poor: 93.5%)

---

## 2. Sub-Models at a Glance

| Factor | Options / Range | Model Effect | Primary Literature |
| :--- | :--- | :--- | :--- |
| **Riding position** | Tops / hoods / drops / aero hoods | Reference CdA 0.408 / 0.324 / 0.307 / 0.275 m² (175 cm, 70 kg) | [3][4][19][20] |
| **Height & weight** | Continuous | Body CdA scales with frontal area $A = 0.0293 H^{0.725} M^{0.425} + 0.0604$ | [2] |
| **Helmet** | Vented / aero road / TT | Aero −0.004 to −0.006 m²; TT −0.008 to −0.012 m² low, +0.004 m² upright | [5][6][9] |
| **Clothing** | Race fit / casual loose | Loose kit adds +0.020 m² (scaled with body size) | [7][8] |
| **Frame** | Climber / aero | Aero frame −0.008 m² | [6] |
| **Rim depth** | 20–90 mm | Deep-rim reduction plus crosswind sail effect at 0–30° yaw | [10][11] |
| **Rim / tire match** | 19–35 mm rim / 23–35 mm tire | Violating the 105% rule discounts deep-rim gains and adds drag | [6][16] |
| **Handlebar width** | 34–46 cm | ±0.0003 to ±0.0009 m² per cm depending on posture | [4][6] |
| **Overshoes / bottles** | Yes/No · 0–2 bottles | Overshoes −0.003 m²; each bottle +0.0012 to +0.0016 m² | [6] |
| **Tire type & surface** | Race / endurance · fresh asphalt to gravel | Crr baseline 0.0029 / 0.0041; surface factor 1.0× to 3.2×; breakpoint 7.2 → 3.2 bar | [13][14][15][16] |
| **Drivetrain** | Good / fair / poor | $\eta$ = 97.6% / 95.8% / 93.5% | [1][12][17] |
| **Altitude & weather** | Altitude, temp, humidity, wind, rain | Air density $\rho$ (≈18% lower at 2,000 m); Crr rises ~1% per °C colder; wet roads add Crr ×1.05, un-drafted spray drag ($k_{\text{spray}} = 0.20$), and cornering grip factor 0.62× | [18] |
| **Drafting** | Solo / peloton / rotating paceline | Apparent-wind wake superposition: trailing −30–40%, deep peloton −60–75% aero drag | [23]–[28] |

> **Accuracy note**: Individual bike fit and posture nuances can shift real-world CdA by roughly ±10%. WattFlow is designed for comparing setups, pacing climbs, optimizing tire pressure, and quantifying relative watt savings.

---

## 3. Performance Labs & 250 m Indoor Velodrome Physics

- **Iso-NP Variable Power Optimizer (`/gpx-pacing-calculator/`)**: Parses local `.gpx` routes entirely client-side, smooths elevation noise, and solves for the fastest segment-by-segment power distribution under a fixed **Normalized Power** constraint ($\mathrm{NP} = (\frac{1}{T}\int P(t)^4\,dt)^{1/4}$), pushing harder on steep slow climbs/headwinds and easing on high-speed descents where aerodynamic drag scales with $v^3$.
- **Apparent-Wind Yaw Sweep & 105% Rule (`/aero-yaw-wind-tunnel/`)**: Evaluates $\mathrm{CdA}(\beta)$ from $-20^\circ$ to $+20^\circ$ apparent yaw alongside real-time 3D CFD-style streamlines, Karman wake vortices, deep-rim sail-effect thrust, and the Poertner 105% external-rim-to-mounted-tire width check.
- **Drivetrain Cadence, Tire Pressure Matrix, CP/W′ Fitter & Physics Academy (`/cycling-physics-lab/`)**: Computes full chainring × cassette cadence matrices, 5×5 surface × tire-width breakpoint pressure matrices, 2-parameter OLS Critical Power ($CP$) & $W'$ power-duration curves synced with Race Lab, heat-adjusted carbohydrate/fluid/sodium race nutrition plans, and live Weight-vs-Aero crossover curves.
- **250 m Banked Timber Velodrome (`/velodrome-hour-record-calculator/`)**: Models an exact 250.000 m clothoid-eased oval with $13^\circ \to 42^\circ$ Hermite banking, lateral path-length elongation ($1 + \kappa d \cos\alpha$), centripetal G-load rolling-resistance amplification, energy-conserving banking-dive slingshot acceleration ($\Delta \mathrm{KE} = m g \Delta h$), fixed-gear cadence efficiency, and Sea-Level (0 m) vs. Highland (1,850 m) air density advantages.
- **Route Difficulty Index & 8-Week Banister PMC Planner (`/cycling-route-difficulty-calculator/`, `/cycling-training-plan-builder/`)**: Scores any road route from `0–100` (Flat through HC+) with multi-W/kg finish times and mechanical kJ energy demand, and models daily Chronic Training Load ($\tau_{\text{CTL}} = 42\text{ d}$), Acute Training Load ($\tau_{\text{ATL}} = 7\text{ d}$), and Form ($\mathrm{TSB} = \mathrm{CTL} - \mathrm{ATL}$) across 3:1 load-recovery mesocycles and race-week tapers.

---

## 4. AI Peloton Race Lab Simulation Model (`/race-beta/`)

WattFlow's interactive 3D Race Lab extends the steady-state power equation into a real-time 30-rider dynamic peloton simulator across **14 original multi-terrain courses (`R1–R14`)**: `Harborfront Crit`, `Crestline Punch`, `Riviera Coast Classic`, `Gale Causeway`, `Oldstone Sectors`, `Skyline Summit`, `Crimson Mesa Canyon`, `Nocturne Bay Crit`, `Mist Cedar Pass`, `Midnight Fjord Sun`, `Volcanic Caldera TT`, `Meridian 250m Velodrome`, `Patagonia Wind Steppe`, and `Dolomite Spires`:

- **Critical Power ($CP$) & Anaerobic Work Capacity ($W'$) Physiology**: Models real-time $W'$ depletion above $CP$ and exponential Skiba-style recovery below $CP$, with cumulative durability decay, redline blowup throttling, and 6 effort zones (`Z1`–`Z6`).
- **Cornering Grip Envelope & Braking Clamp**: Each course turn enforces a lateral friction speed limit $v_{\max} = \sqrt{\mu g R}$ scaled by surface (asphalt vs. cobblestones $\mu = 0.48$), road wetness ($0.62\times$), and rider cornering skill — excess pedaling above the clamp is tracked as wasted corner energy.
- **Dynamic Apparent-Wind Drafting, Weather Fronts & Echelons**: Every rider evaluates multi-rider wake shelter in the local apparent-wind coordinate frame; strong crosswinds trigger diagonal echelon staggering, gutter exposure, and team lead-out trains, while dynamic mid-race storm fronts shift cloud cover, rainfall, and tarmac puddle wetness continuously.
- **Grand Tour, Ghost Pacers, Structured Workouts & Telemetry**: Supports a 6-stage Mini Grand Tour with 4 classification jerseys (Yellow GC, Green Points, Polka KOM, Red Combative) and stage-to-stage recovery fatigue, 3D holographic Ghost Pacers (Personal Best / Target Time / Leaderboard), live 10-language DS Team Radio, structured `.ZWO`/`.MRC`/`.ERG` workouts inside the peloton, Web Bluetooth trainers/sensors (`FTMS`, `CPS`, `CSC`, `HRS`) + Gamepad input, and standard `.FIT` v2.0 / TCX v2 / RFC-4180 CSV telemetry exports.

---

## 5. References (28 Peer-Reviewed & Empirical Sources)

1. Martin, J. C., Milliken, D. L., Cobb, J. E., McFadden, K. L., & Coggan, A. R. (1998). Validation of a mathematical model for road cycling power. *Journal of Applied Biomechanics*, 14(3), 276–291.
2. Bassett, D. R., Kyle, C. R., Passfield, L., Broker, J. P., & Burke, E. R. (1999). Comparing cycling world hour records, 1967–1996: modeling with empirical data. *Medicine & Science in Sports & Exercise*, 31(11), 1665–1676.
3. Debraux, P., Grappe, F., Manolova, A. V., & Bertucci, W. (2011). Aerodynamic drag in cycling: methods of assessment. *Sports Biomechanics*, 10(3), 197–218.
4. Crouch, T. N., Burton, D., LaBry, Z. A., & Blair, K. B. (2017). Riding against the wind: a review of competition cycling aerodynamics. *Sports Engineering*, 20(2), 81–110.
5. Blocken, B., van Druenen, T., Toparlar, Y., & Andrianne, T. (2018). Aerodynamic analysis of different cyclist hill descent positions. *Journal of Wind Engineering and Industrial Aerodynamics*, 181, 27–45.
6. Malizia, F., & Blocken, B. (2020). Bicycle aerodynamics: History, state-of-the-art and future perspectives. *Journal of Wind Engineering and Industrial Aerodynamics*, 200, 104134.
7. Kyle, C. R., & Burke, E. R. (1984). Improving the racing bicycle. *Mechanical Engineering*, 106(9), 34–45.
8. Brownlie, L., Kyle, C., Carbo, J., Demarest, N., Harber, E., MacDonald, R., & Nordstrom, M. (2009). Streamlining the time trial apparel of cyclists: the Nike Swift Spin project. *Sports Technology*, 2(1–2), 53–60.
9. Chabroux, V., Barelle, C., & Favier, D. (2012). Aerodynamics of cyclist posture, bicycle and helmet characteristics in time trial stage. *Journal of Applied Fluid Mechanics*, 5(3), 117–124.
10. Tew, G. S., & Sayers, A. T. (1999). Aerodynamics of yawed racing cycle wheels. *Journal of Wind Engineering and Industrial Aerodynamics*, 82(1–3), 209–222.
11. Greenwell, D. I., Wood, N. J., Bridge, E. K. L., & Addy, R. J. (1995). Aerodynamic characteristics of low-drag bicycle wheels. *The Aeronautical Journal*, 99(983), 109–120.
12. Spicer, J. B., Richardson, C. J. K., Ehrlich, M. J., Bernstein, J. R., Fukuda, M., & Terada, M. (2001). Effects of frictional loss on bicycle chain drive efficiency. *Journal of Mechanical Design*, 123(4), 598–605.
13. Grappe, F., Candau, R., Barbier, B., Hoffman, M. D., Belli, A., & Rouillon, J.-D. (1999). Influence of tyre pressure and vertical load on coefficient of rolling resistance and simulated cycling performance. *Ergonomics*, 42(10), 1361–1371.
14. Wilson, D. G., & Schmidt, T. (2020). *Bicycling Science* (4th ed.). MIT Press.
15. Bierman, J. Bicycle Rolling Resistance — road tire drum test database.
16. Poertner, J. / SILCA & Anhalt, T. On-road rolling resistance, impedance, and breakpoint tire pressure field-test studies.
17. Smith, J. (Friction Facts) & Kerin, A. (Zero Friction Cycling). Chain and drivetrain efficiency test reports.
18. ISO 2533:1975 Standard Atmosphere; Tetens, O. (1930). Über einige meteorologische Begriffe. *Zeitschrift für Geophysik*, 6, 297–309.
19. Lukes, R. A., Chin, S. B., & Haake, S. J. (2005). The understanding and development of cycling aerodynamics. *Sports Engineering*, 8(2), 59–74.
20. García-López, J., Rodríguez-Marroyo, J. A., Juneau, C.-E., Peleteiro, J., Martínez, A. C., & Villa, J. G. (2008). Reference values and improvement of aerodynamic drag in professional cyclists. *Journal of Sports Sciences*, 26(3), 277–286.
21. Pennycuick, C. J. (2008). *Modelling the Flying Bird*. Academic Press.
22. *Birds of the World* (Cornell Lab of Ornithology). Great White Pelican (*Pelecanus onocrotalus*) species account.
23. Kyle, C. R. (1979). Reduction of wind resistance and power output of racing cyclists and runners travelling in groups. *Ergonomics*, 22(4), 387–397.
24. Blocken, B., Defraeye, T., Koninckx, E., Carmeliet, J., & Hespel, P. (2013). CFD simulations of the aerodynamic drag of two drafting cyclists. *Computers & Fluids*, 71, 435–445.
25. Blocken, B., van Druenen, T., Toparlar, Y., Malizia, F., Mannion, P., Andrianne, T., Marchal, T., Maas, G.-J., & Diepens, J. (2018). Aerodynamic drag in cycling pelotons: New insights by CFD simulation and wind tunnel testing. *Journal of Wind Engineering and Industrial Aerodynamics*, 179, 319–337.
26. Broker, J. P., Kyle, C. R., & Burke, E. R. (1999). Racing cyclist power requirements in the 4000-m individual and team pursuits. *Medicine & Science in Sports & Exercise*, 31(11), 1677–1685.
27. Barry, N., Burton, D., Sheridan, J., Thompson, M., & Brown, N. A. T. (2015). Aerodynamic drag interactions between cyclists in a team pursuit. *Sports Engineering*, 18(2), 93–103.
28. Belloli, M., Giappino, S., Robustelli, F., & Somaschini, C. (2016). Drafting effect in cycling: Investigation by wind tunnel tests. *Procedia Engineering*, 147, 38–43.
