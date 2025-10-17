# carbon-footprint-web


# 🌍 Personal Carbon Footprint — Interactive Demo

**低碳出行互动演示 | 微信小程序与网页版**

---

## 📖 Overview | 项目概述

This project is an **interactive carbon footprint calculator** designed for classroom demonstrations and public awareness of **low-carbon living**.
Users can estimate their **annual transport emissions (CO₂e)** based on different travel modes — car, bus, metro, bike, **e-bike**, walking, and flight — using a simple, Apple-style visual interface.

本项目是一个用于课堂与公众教育的 **个人碳足迹互动演示工具**。
用户可以通过选择不同的出行方式（自驾、公交、地铁、电动自行车、骑行、步行、航班），输入平均里程，直观估算每年二氧化碳排放量（CO₂e）。

---

## 💡 Key Features | 主要特性

* 🧮 **Real-time calculation** — dynamic CO₂e estimate by distance and frequency
* 🎨 **Apple-style UI** — soft gradient backgrounds & floating “bubbles” for interaction
* 🪞 **Visualization of impact** — total emissions shown with yearly equivalence (tCO₂e)
* 🧭 **Fully client-side** — runs directly in browser, no server or data upload
* 🌱 **Educational focus** — optimized for sustainability reports, classroom demos, or public exhibits

---

## 🚴‍♀️ Emission Factors (kg CO₂e per km)

| Mode         | Factor    | Description                         |
| ------------ | --------- | ----------------------------------- |
| 🚗 Car       | 0.20      | Average gasoline vehicle            |
| 🚌 Bus       | 0.10      | Public transport (shared)           |
| 🚇 Metro     | 0.04      | Electric train                      |
| ⚡ **E-Bike** | **0.022** | Charging electricity (average grid) |
| 🚴‍♀️ Bike   | 0.016     | Human energy (food life-cycle)      |
| 🚶 Walk      | 0.026     | Food-based energy cost              |
| ✈️ Flight    | 0.18      | Domestic short-haul average         |

---

## 🧩 How It Works | 使用方法

1. Open `index.html` in any modern browser (Chrome, Edge, Safari).
2. Tap a bubble (e.g. “Car” or “E-Bike”).
3. Enter your average mileage per week/month/year.
4. See your estimated annual CO₂ emissions.
5. Tap “Confirm” to view your total footprint and compare transport modes.
6. Tap anywhere to return to the main screen.

---

## 📊 Example Interpretation | 数据解读

* 1 year of driving ≈ **3 t CO₂e** (≈ 140 trees absorbing CO₂ for 1 year)
* 1 Beijing ↔ Shanghai flight ≈ **0.4 t CO₂e** (≈ 18 trees)
* 1 person’s average annual footprint ≈ **8 t CO₂e = 360 trees/year**

---

## 🪶 Author & Purpose | 作者与目的

as part of a classroom presentation on **carbon neutrality and behavioral policy**.
The project demonstrates how digital participation tools can raise environmental awareness and link public policy with everyday life choices.

用于课堂演示“碳中和与行为政策”主题，展示数字交互如何增强公众环保意识。

---

## ⚠️ Disclaimer | 免责声明

All values are **approximate** and intended for **educational purposes only**.
No personal data is collected or stored.

所有排放系数均为近似估算，仅供**教学与演示用途**，不构成实际碳核算结果。

---

## 🧱 Project Structure | 项目结构

```
carbon-footprint-demo/
│
├── index.html        # Main interactive page
├── README.md         # Documentation (this file)
└── assets/           # Optional icons, visuals, etc.
```

---

## 🪴 Suggested Use in Presentation | 演示建议

After users calculate their emissions, conclude with:

> “Each of us emits around **8 tons of CO₂ a year** — that equals the work of **360 trees** absorbing carbon for a whole year.
> We can’t plant our way out. We must **change our way of life.**”

