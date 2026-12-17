<img width="100%" src="https://raw.githubusercontent.com/ihffu3/ihffu3/main/assets/profile/shanghai.svg" alt="祝宇畅 · 同济大学通信工程 · 黄昏的上海天际线、无线电波与列车" />

<p align="center"><a href="https://github.com/ihffu3/ihffu3/blob/main/README.md">EN</a> / <strong>中文</strong>&nbsp; · &nbsp;<a href="#无线通信">通信</a>&nbsp; · &nbsp;<a href="#机器人与视频算法">项目</a>&nbsp; · &nbsp;<a href="#竞赛成绩">竞赛</a></p>

<p align="center">我是<strong>祝宇畅</strong>，同济大学通信工程本科生。<br>研究 5G 专网、无线覆盖和信道预测，也做嵌入式开发和机器人软硬件联调。</p>

## 无线通信

<a href="https://github.com/ihffu3/cellops-5g/blob/main/README_CN.md"><img src="https://raw.githubusercontent.com/ihffu3/ihffu3/main/assets/profile/cellops.svg" width="29%" align="right" alt="CellOps · 5G 小区配置平台" /></a>

### [CellOps · 5G 小区编排](https://github.com/ihffu3/cellops-5g/blob/main/README_CN.md)

我独立开发了桌面工具 CellOps，统一核验 Open5GS 与 gNB 的配置。实习期间还独立搭建了 5G SA 小区，完成 9 台终端间的 IMS 语音互通测试。

管理页面比 N2 连接先恢复。[查看客户端如何接续监测，避免重复重启 →](https://github.com/ihffu3/cellops-5g/blob/main/docs/recovery.md)<br clear="right" />

<a href="https://github.com/ihffu3/wireless-coverage-planner/blob/main/README_CN.md"><img src="https://raw.githubusercontent.com/ihffu3/ihffu3/main/assets/profile/campus.svg" width="29%" align="right" alt="三维覆盖规划工作台" /></a>

### [三维覆盖与基站优化](https://github.com/ihffu3/wireless-coverage-planner/blob/main/README_CN.md)

在最多 3 个基站、120 次评估的约束下，合成校园的覆盖率从 **45.12% 提升至 79.17%**。仅在接收功率和 SINR 均达标时计入覆盖面积。

[对比覆盖图](https://github.com/ihffu3/wireless-coverage-planner/blob/main/docs/campus.svg)　·　[复现三个合成场景 →](https://github.com/ihffu3/wireless-coverage-planner/blob/main/benchmark.py)<br clear="right" />

<a href="https://doi.org/10.1016/j.phycom.2026.103495"><img src="https://raw.githubusercontent.com/ihffu3/ihffu3/main/assets/profile/channel.svg" width="29%" align="right" alt="高速移动场景的 CSI 预测论文" /></a>

### [信道预测与下行性能](https://doi.org/10.1016/j.phycom.2026.103495)

*Physical Communication* · 第 81 卷 · 103495 · 2026 年 · 独著

历史 CSI 无噪声时，PC-Wiener 在 12 组仿真中的预测误差均低于 Lite-DTCN，预测乘加次数约为后者的 **十分之一**。研究进一步检验预测误差降低能否提高下行频谱效率。

[阅读论文](https://doi.org/10.1016/j.phycom.2026.103495 "Neural and classical CSI prediction: Accuracy, prediction cost, and downlink performance")　·　[代码与实验数据 →](https://github.com/ihffu3/Lite-DTCN_Manuscript-data)<br clear="right" />

## 机器人与视频算法

<p align="center">
  <a href="https://github.com/ihffu3/ros-mobile-robot/blob/main/README_CN.md"><img width="31%" src="https://raw.githubusercontent.com/ihffu3/ihffu3/main/assets/profile/robot.svg" alt="ROS 无人车" /></a>
  <a href="https://github.com/ihffu3/rt1064-smart-car-path-planning"><img width="31%" src="https://raw.githubusercontent.com/ihffu3/ihffu3/main/assets/profile/board.svg" alt="RT1064 智能车" /></a>
  <a href="https://github.com/ihffu3/video-highlight-editing/blob/main/README_CN.md"><img width="31%" src="https://raw.githubusercontent.com/ihffu3/ihffu3/main/assets/profile/video.svg" alt="视频高光剪辑" /></a>
</p>

- **[ROS 无人车](https://github.com/ihffu3/ros-mobile-robot/blob/main/README_CN.md)**　独立完成竞赛系统，开源导航计算与状态监测模块。[离线回放](https://github.com/ihffu3/ros-mobile-robot/blob/main/demo.py)激光断流、时钟跳变与数据恢复过程。
- **[RT1064 智能车](https://github.com/ihffu3/rt1064-smart-car-path-planning)**　通过 UART 接入 OpenART 视觉坐标，集成路径规划与 PID 控制，设计并调试电机驱动板，在 9 张自建地图上完成主机离线测试。
- **[视频高光剪辑](https://github.com/ihffu3/video-highlight-editing/blob/main/README_CN.md)**　通过多教师蒸馏、偏好对齐与三路画幅裁剪，在单卡上完成高光区间预测和主体裁剪。

## 竞赛成绩

🏆 <code>2026</code> **国赛一等奖，全国第 2 名**　全球校园人工智能算法精英大赛 · 视频高光剪辑<br>
🏅 <code>2026</code> **Finalist（F 奖）**　美国大学生数学建模竞赛 · B 题<br>
🥉 <code>2026</code> **华东赛区省级三等奖**　第 21 届全国大学生智能汽车竞赛<br>
🥈 <code>2025</code> **二等奖**　数维杯数学建模竞赛

## 技术工具

**通信与信号处理**  <code>Open5GS</code> <code>5G SA</code> <code>IMS</code> <code>MIMO-OFDM</code> <code>MATLAB</code> <code>NumPy</code> <code>SciPy</code>

**嵌入式与硬件**  <code>C/C++</code> <code>ROS 1</code> <code>RT1064</code> <code>UART</code> <code>PWM</code> <code>PID</code> <code>PCB 设计与板级调试</code>

**软件开发**  <code>Python</code> <code>Qt</code> <code>FastAPI</code> <code>TypeScript</code> <code>React</code> <code>Three.js</code> <code>SQL</code> <code>Git</code> <code>自动化测试</code>
