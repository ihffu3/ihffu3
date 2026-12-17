# 祝宇畅 · Yuchang Zhu

[English](https://github.com/ihffu3/ihffu3/blob/main/README.md)

同济大学通信工程本科生，关注 **5G 专网、无线覆盖优化与信道预测**，也做嵌入式开发和机器人软硬件联调。

## 无线通信

### [CellOps · 5G 小区自动配置与编排平台](https://github.com/ihffu3/cellops-5g/blob/main/README_CN.md)

独立开发桌面工具，协调 Open5GS 核心网和 gNB 的参数配置。在一次受控重启测试中，基站管理页面先于 N2 连接恢复。[断连恢复案例](https://github.com/ihffu3/cellops-5g/blob/main/docs/recovery.md)展示客户端中断后，如何接续监测、避免重复重启，并分别核验管理面、控制面与终端业务。

在 5G 网络工程实习期间，独立搭建了可提供数据业务的 5G SA 小区，完成 9 台终端间的 IMS 语音互通测试。

### [三维无线网络覆盖仿真与基站部署优化](https://github.com/ihffu3/wireless-coverage-planner/blob/main/README_CN.md)

在最多 3 个基站、120 次方案评估的约束下，合成校园的覆盖率从 **45.12% 提升至 79.17%**。统计覆盖面积时，接收功率和 SINR 均须达到门限。[复现校园、办公园区和工业园区实验](https://github.com/ihffu3/wireless-coverage-planner/blob/main/benchmark.py)。

![同一合成校园在站址和功率调整前后的覆盖图](https://raw.githubusercontent.com/ihffu3/wireless-coverage-planner/main/docs/campus.svg)

### [高速移动场景下的 CSI 预测与下行性能评估](https://doi.org/10.1016/j.phycom.2026.103495)

独著论文 [Neural and classical CSI prediction: Accuracy, prediction cost, and downlink performance](https://doi.org/10.1016/j.phycom.2026.103495)，发表于 *Physical Communication* 第 81 卷，文章号 103495（2026）。[代码与实验数据](https://github.com/ihffu3/Lite-DTCN_Manuscript-data)

在历史 CSI 无噪声的 12 组仿真中，PC-Wiener 的预测误差均低于 Lite-DTCN，预测乘加次数约为后者的十分之一。研究进一步通过下行预编码比较，检验预测误差的改善能否转化为频谱效率收益。

## 机器人与视频算法

| 项目 | 技术内容 |
| --- | --- |
| [ROS 1 无人车](https://github.com/ihffu3/ros-mobile-robot/blob/main/README_CN.md) | 独立完成竞赛系统。开源导航计算与状态监测模块，可[离线回放](https://github.com/ihffu3/ros-mobile-robot/blob/main/demo.py)激光断流、系统校时和数据恢复过程。 |
| [RT1064 智能车路径规划](https://github.com/ihffu3/rt1064-smart-car-path-planning) | 通过 UART 接入 OpenART 视觉坐标，集成路径规划与 PID 控制，设计和调试电机驱动板，在 9 张自建地图上完成主机离线测试。 |
| [视频大模型高光剪辑](https://github.com/ihffu3/video-highlight-editing/blob/main/README_CN.md) | 通过多教师蒸馏、偏好对齐与三路画幅裁剪，在单卡上完成高光区间预测和主体裁剪。 |

## 竞赛成绩

- **2026**　全球校园人工智能算法精英大赛 · 视频高光剪辑 · 国赛一等奖，全国第 2 名
- **2026**　美国大学生数学建模竞赛 · B 题 · Finalist（F 奖）
- **2026**　第 21 届全国大学生智能汽车竞赛 · 华东赛区省级三等奖
- **2025**　数维杯数学建模竞赛 · 二等奖

## 技术工具

- **通信与信号处理**　Open5GS、5G SA、IMS、MIMO-OFDM、MATLAB、NumPy、SciPy
- **嵌入式与硬件**　C/C++、ROS 1、RT1064、UART、PWM、PID、PCB 设计与板级调试
- **软件开发**　Python、Qt、FastAPI、TypeScript、React、Three.js、SQL、Git、自动化测试
