# WattFlow — 免费 3D 公路车功率 ⇄ 速度与跟车物理计算器

[![在线体验](https://img.shields.io/badge/在线体验-wattflow.cc-ff6b6b?style=for-the-badge)](https://wattflow.cc/zh-cn/)
[![支持语言](https://img.shields.io/badge/语言-10%20种-ffd23f?style=for-the-badge)](https://wattflow.cc/zh-cn/)
[![免费免登录](https://img.shields.io/badge/免费-免登录-6bcb77?style=for-the-badge)](https://wattflow.cc/zh-cn/)

[English](./README.md) | 简体中文

![WattFlow 公路车功率速度计算器](./assets/wattflow-preview.png)

> 本仓库为 **[WattFlow（wattflow.cc）](https://wattflow.cc/zh-cn/)** 的公开文档、骑行物理模型说明、数据速查表与社区问题反馈仓库（不包含应用程序源码）。

---

## 🌐 免费在线使用（免注册、打开即用）

| 专题计算器 | 中文入口 | 英文入口 |
| :--- | :--- | :--- |
| **全功能公路车功率 ⇄ 速度计算器** | [wattflow.cc/zh-cn/](https://wattflow.cc/zh-cn/) | [wattflow.cc](https://wattflow.cc/) |
| **跟车蹭风与大集团省瓦计算器** | [wattflow.cc/zh-cn/cycling-drafting-calculator/](https://wattflow.cc/zh-cn/cycling-drafting-calculator/) | [English](https://wattflow.cc/cycling-drafting-calculator/) |
| **公路车胎压与滚动阻力 Crr 计算器** | [wattflow.cc/zh-cn/bike-tire-pressure-calculator/](https://wattflow.cc/zh-cn/bike-tire-pressure-calculator/) | [English](https://wattflow.cc/bike-tire-pressure-calculator/) |
| **风阻面积 CdA 与 105% 法则计算器** | [wattflow.cc/zh-cn/cycling-cda-calculator/](https://wattflow.cc/zh-cn/cycling-cda-calculator/) | [English](https://wattflow.cc/cycling-cda-calculator/) |
| **爬坡功率、功体比 W/kg 与 VAM 计算器** | [wattflow.cc/zh-cn/climbing-power-calculator/](https://wattflow.cc/zh-cn/climbing-power-calculator/) | [English](https://wattflow.cc/climbing-power-calculator/) |
| **100W – 450W 功率换算速度速查器** | [wattflow.cc/zh-cn/watts-to-speed/](https://wattflow.cc/zh-cn/watts-to-speed/) | [English](https://wattflow.cc/watts-to-speed/) |
| **顶风顺风与侧风偏航角计算器** | [wattflow.cc/zh-cn/cycling-wind-calculator/](https://wattflow.cc/zh-cn/cycling-wind-calculator/) | [English](https://wattflow.cc/cycling-wind-calculator/) |
| **GPX 赛道等 NP 配速规划器** | [wattflow.cc/zh-cn/gpx-pacing-calculator/](https://wattflow.cc/zh-cn/gpx-pacing-calculator/) | [English](https://wattflow.cc/gpx-pacing-calculator/) |
| **气动偏航角与 3D 风洞实验室** | [wattflow.cc/zh-cn/aero-yaw-wind-tunnel/](https://wattflow.cc/zh-cn/aero-yaw-wind-tunnel/) | [English](https://wattflow.cc/aero-yaw-wind-tunnel/) |
| **骑行物理实验室（气动 vs 减重）** | [wattflow.cc/zh-cn/cycling-physics-lab/](https://wattflow.cc/zh-cn/cycling-physics-lab/) | [English](https://wattflow.cc/cycling-physics-lab/) |
| **250m 木质场地馆与一小时纪录计算器** | [wattflow.cc/zh-cn/velodrome-hour-record-calculator/](https://wattflow.cc/zh-cn/velodrome-hour-record-calculator/) | [English](https://wattflow.cc/velodrome-hour-record-calculator/) |
| **骑行路线难度与完赛时间计算器** | [wattflow.cc/zh-cn/cycling-route-difficulty-calculator/](https://wattflow.cc/zh-cn/cycling-route-difficulty-calculator/) | [English](https://wattflow.cc/cycling-route-difficulty-calculator/) |
| **8 周周期化训练计划与 PMC (CTL/TSB)** | [wattflow.cc/zh-cn/cycling-training-plan-builder/](https://wattflow.cc/zh-cn/cycling-training-plan-builder/) | [English](https://wattflow.cc/cycling-training-plan-builder/) |
| **3D AI 虚拟公路赛实验室（14 条赛道）** | [wattflow.cc/race-beta/?lang=zh-CN](https://wattflow.cc/race-beta/?lang=zh-CN) | [English](https://wattflow.cc/race-beta/) |

---

## ✨ 核心特色

- **28 篇文献验证的物理模型**：以 Martin 等（1998）场地实测验证的公路骑行功率方程（$R^2 = 0.97$，标准误 2.7 W）为核心，涵盖海拔气压、湿空气密度、风阻面积 CdA、滚阻 Crr、雨雾喷溅阻力、传动效率 η 与视风偏航角。
- **实时联动 3D 车手、3D 风洞与全套性能实验室**：调整身高体重、骑行姿势、头盔、车架、轮组框高、风向天气或大集团编队时，3D 车手与队形即时同步变化；内置 **3D 气动风洞实验室**（0°–20° 偏航角扫描与 105% 法则）、**GPX 赛道等 NP 配速实验室**（导出把立贴纸与 CSV）、**齿比与胎压双轴矩阵**、**CP / W′ 曲线拟合与竞赛补给规划**、**5 项交互式物理学院实验**、**250m 场地一小时纪录计算器**、**路线难度指数分析器**及 **8 周 Banister PMC 训练计划生成器**。
- **大集团 / 拉火车 / 侧风梯队跟车模拟**：在视风坐标系中叠加尾流遮蔽，标定自 Kyle (1979) 与 Blocken 等 (2013, 2018) 的风洞与 CFD 研究。
- **临界胎压推荐与 105% 轮组法则**：结合 Grappe 胎体滞后与 SILCA / Anhalt 实路颠簸损失模型，避免“胎压越硬越慢”；同时实时检测轮圈外宽与实测胎宽是否满足 105% 法则。
- **内置 3D AI 虚拟公路赛场（14 条原创多地形赛道 `R1–R14`）**：支持实时观战 30 人 AI 大集团战术博弈，或使用虚拟功率、手柄及蓝牙智能骑行台与传感器（FTMS / CPS / CSC / HRS，支持 0 RPM 弯道断功）亲自挑战 14 条原创赛道——涵盖港湾绕圈、海风长堤侧风梯队、古石古典赛、夜湾霓虹绕圈、雾杉山口、极昼峡湾日不落、黑曜火山计时、子午线 250m 42° 倾斜室内木质场地馆、巴塔哥尼亚狂风草原与多洛米蒂双峰皇后赛段；内置 6 赛段迷你大环赛、4 人车队战术指令与语音总监、生涯车库、每日全球种子挑战、3D 全息幽灵配速兔、10 语言车队总监无线电、14 套 `.ZWO`/`.MRC` 结构化 ERG 间歇课表、5 幕赛事纪实回放、WCAG 无障碍色板与 `.FIT` / TCX / CSV 遥测导出。
- **一键省瓦建议、10 种语言 & 配置直链**：自动对比每项装备或姿势能省下多少瓦、快多少秒，支持 10 种语言、公制/美制单位及一键分享配置。

---

## ⚡ 常用功率 ⇄ 速度与跟车省瓦速查

基准条件：175 cm / 70 kg 车手、7.8 kg 公路车、28 mm 竞技胎（5.5 bar）、普通柏油平路、海平面、20 °C、无风。

### 150 W – 400 W 能骑多快？

| 功率 | 平路·上把位 | 平路·下把位 | 平路·气动配置* | 5% 爬坡速度 (VAM) |
| :--- | :--- | :--- | :--- | :--- |
| **150 W** | 30.7 km/h | 31.2 km/h | 32.9 km/h | 12.1 km/h (605 m/h) |
| **200 W** | 34.1 km/h | 34.7 km/h | 36.7 km/h | 15.6 km/h (781 m/h) |
| **250 W** | 37.1 km/h | 37.7 km/h | 39.8 km/h | 18.8 km/h (942 m/h) |
| **300 W** | 39.6 km/h | 40.3 km/h | 42.6 km/h | 21.8 km/h (1090 m/h) |
| **350 W** | 41.8 km/h | 42.6 km/h | 45.0 km/h | 24.5 km/h (1225 m/h) |
| **400 W** | 43.9 km/h | 44.6 km/h | 47.2 km/h | 27.0 km/h (1349 m/h) |

*\*气动配置 = 上把位小臂水平 + 气动头盔 + 气动车架 + 60 mm 高框轮组。*

### 30 – 45 km/h 单飞 vs 跟车蹭风（轮距 0.5 m）

| 巡航速度 | 单飞（上把位） | 紧跟第 2 位 | 5 人轮换平均 | 20 人大集团内部 |
| :--- | :--- | :--- | :--- | :--- |
| **30 km/h** | 142 W | 102 W (−28%) | 104 W (−27%) | 61 W (−57%) |
| **35 km/h** | 214 W | 151 W (−29%) | 154 W (−28%) | 87 W (−59%) |
| **40 km/h** | 309 W | 215 W (−30%) | 219 W (−29%) | 119 W (−61%) |
| **45 km/h** | 429 W | 296 W (−31%) | 302 W (−30%) | 159 W (−63%) |

👉 查看完整爬坡 W/kg、胎压、CdA、顶风/侧风偏航角、等 NP 配速、气动 vs 减重交叉点、场地一小时纪录、路线难度分与 Banister PMC 训练计划数据表：**[docs/BENCHMARKS.md](./docs/BENCHMARKS.md)**  
👉 查看物理方程、AI 赛场模型与 28 篇参考文献：**[docs/PHYSICS_MODEL.md](./docs/PHYSICS_MODEL.md)**

---

## 💬 问题反馈与建议

如果你有文献校对、翻译修正或新功能建议，欢迎直接在本仓库提交 Issue！
