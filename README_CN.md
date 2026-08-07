# 你好，我是祝宇畅

同济大学通信工程本科生，通过课程与团队项目积累嵌入式开发、视觉处理、信号处理及硬件调试经验。

## 方向

- 嵌入式系统与机器人
- 计算机视觉
- 数字信号处理
- 机器学习应用

## 技术能力

- **编程语言：** C/C++、Python
- **嵌入式 / 硬件：** NXP i.MX RT1064、UART 通信、PID 调参、原理图与 PCB 调试
- **视觉 / 信号处理：** OpenCV、NumPy、Pandas、Matplotlib、scikit-image；图像插值、2D FFT/IFFT、频域滤波
- **工具：** Git、Keil MDK、嘉立创EDA、LaTeX
- **硬件调试：** 示波器、万用表

## 代表项目

### [RT1064 智能车路径规划系统](https://github.com/ihffu3/rt1064-smart-car-path-planning)

基于 NXP i.MX RT1064 的嵌入式机器人系统，集成视觉输入、任务规划与电机控制链路。

- 参与三阶段任务集成，衔接 UART 坐标解析、任务状态控制、路径规划与 PID 调参。
- 将 OpenART mini 视觉信息流程接入 RT1064 嵌入式控制链路。
- 使用 9 张自建 `12 × 16` 地图开展主机侧离线测试，记录到毫秒级规划时间。

### [MySQL 性能测试](https://github.com/ihffu3/mysql-performance-benchmark)

基于 MySQL 8.4 的大规模数据存储与性能测试项目，覆盖数据生成、查询分析和索引评价。

- 完成 30 张关系表、约 3 亿条记录的数据规模测试。
- 使用 Python 生成数据，通过 Batch `INSERT` 按每批 30,000 行提交。
- 对比全表扫描、索引查询和覆盖索引计数，并在更新测试前修正 `DECIMAL` 精度问题。

### [图像插值与质量评价](https://github.com/ihffu3/image-interpolation-quality-evaluation)

面向图像放大的模块化算法实现与质量评价流程。

- 使用 Python 和 NumPy 直接实现最近邻、双线性和双三次插值。
- 构建图像处理、指标计算、CSV 输出和可视化流程。
- 使用 MSE、PSNR 和 SSIM 评价输出质量；已有测试图像中双三次插值的综合质量最佳。

## 竞赛经历

- **第21届全国大学生智能汽车大赛**
  - 参与基于嵌入式平台的智能车系统开发团队。
  - 参与 NXP i.MX RT1064 平台车辆系统集成、UART 通信、路径规划、PID 调试及软硬件联调。
  - 积累 MCU 开发、视觉通信和软硬件协同开发经验。
- **2026 MCM Problem B：** 参与运输成本/工期模型、环境影响模型及论文修改，使用 Python、SciPy 和 LaTeX。
- **NVQlink 挑战杯项目：** 使用 Python 完成财务情景、订阅定价与敏感性分析；结果为模型测算，不代表实际经营数据。

## 联系方式

- **GitHub：** https://github.com/ihffu3
