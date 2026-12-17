# Yuchang Zhu · 祝宇畅

[中文主页](https://github.com/ihffu3/ihffu3/blob/main/README_CN.md)

I study Communication Engineering at Tongji University. I work on **5G private networks, wireless coverage and channel prediction**. I also build embedded systems and software for mobile robots.

## Wireless communications

### [CellOps · 5G SA configuration and recovery](https://github.com/ihffu3/cellops-5g)

I built a desktop tool to coordinate Open5GS and gNB settings. During a controlled restart, the management interface recovered before the N2 connection. The [recovery case study](https://github.com/ihffu3/cellops-5g/blob/main/docs/recovery.md) shows how a new client resumes monitoring without issuing another restart.

During my network engineering internship, I brought up a 5G SA cell with data service and tested IMS voice calls across nine devices.

### [3D wireless coverage planner](https://github.com/ihffu3/wireless-coverage-planner)

With a limit of three base stations and 120 evaluations, the planner increased simulated campus coverage from **45.12% to 79.17%**. Coverage requires both received power and SINR to meet their thresholds. [Run all three synthetic scenarios](https://github.com/ihffu3/wireless-coverage-planner/blob/main/benchmark.py).

![Initial and optimized coverage on the same synthetic campus with three base stations](https://raw.githubusercontent.com/ihffu3/wireless-coverage-planner/main/docs/campus.svg)

### [Neural and classical CSI prediction: Accuracy, prediction cost, and downlink performance](https://doi.org/10.1016/j.phycom.2026.103495)

Yuchang Zhu · *Physical Communication*, 81 (2026), 103495 · [Code and data](https://github.com/ihffu3/Lite-DTCN_Manuscript-data)

I compared classical and neural CSI predictors under a common downlink evaluation. With clean channel histories, PC-Wiener achieved lower prediction error than Lite-DTCN in all twelve settings with about one tenth of the prediction MACs. I also checked whether lower error translated into higher downlink spectral efficiency.

## Robotics and video

| Project | What to explore |
| --- | --- |
| [ROS 1 mobile robot](https://github.com/ihffu3/ros-mobile-robot) | I developed the competition system independently. The open-source modules replay sensor outages, clock corrections and recovery checks. [Try the offline demo](https://github.com/ihffu3/ros-mobile-robot/blob/main/demo.py). |
| [RT1064 smart car](https://github.com/ihffu3/rt1064-smart-car-path-planning) | OpenART vision over UART, path planning, PID control and motor-driver PCB development. The planner was tested offline on nine custom maps. |
| [Video highlight editing](https://github.com/ihffu3/video-highlight-editing) | Multi-teacher distillation, preference alignment and aspect-aware cropping for a single-GPU editor. |

## Competition results

- **2026** · Global Campus AI Algorithm Elite Competition, video highlight editing · National First Prize, 2nd in the track
- **2026** · Mathematical Contest in Modeling, Problem B · Finalist
- **2026** · 21st National Undergraduate Intelligent Vehicle Competition · Third Prize, East China region
- **2025** · Shuwei Cup mathematical modeling competition · Second Prize

## Tools I use

- **Radio and signal processing** · Open5GS, 5G SA, IMS, MIMO-OFDM, MATLAB, NumPy, SciPy
- **Embedded systems** · C/C++, ROS 1, RT1064, UART, PWM, PID, PCB layout and board bring-up
- **Software** · Python, Qt, FastAPI, TypeScript, React, Three.js, SQL, Git and automated testing
