---
title: 光收发器
description: 光收发器（Optical Transceiver）是一种集发射与接收功能于一体的封装器件，是光网络设备的重要组成部分，负责在电信号与光信号之间完成相互转换。本案例构建了外调制 NRZ 发射机与 PIN 直接检测接收机组成的光收发链路，通过时域仿真分析信号从发射端到接收端的演化过程。案例重点展示时域仿真参数（时间窗口、采样率、采样点数）的确定方法，并利用眼图分析器考察信道衰减对接收眼图的影响，即衰减增大使接收信号功率下降、热噪声影响相对增强，眼图逐渐闭合，为光收发链路的设计与信号完整性评估提供仿真参考。
language: zh-CN
businessId: optical-transceiver
keywords: Interconnect,光收发器
coverImg: https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/optical_transceiver_schematic_diagram.png
updateDate: 2026-11-12 16:04:11
---

# 前言

光收发器（Optical Transceiver）是一种集发射与接收功能于一体的封装器件，是光网络设备的重要组成部分，负责在电信号与光信号之间完成相互转换。本案例电路由外调制 NRZ 的发射机和基于 PIN 光电二极管的接收机组成，通过时域仿真分析信号从发射端到接收端的演化过程。案例重点展示时域仿真参数（时间窗口、采样率、采样点数）的确定方法，并利用眼图分析器考察信道衰减对接收眼图的影响：衰减增大使接收信号功率下降，热噪声影响相对增强，眼图逐渐闭合。该案例可为光收发链路的设计与信号完整性评估提供仿真参考。

# 仿真设置

SimWorks Interconnect 的数据流仿真器支持时域仿真，其中每个数据均为带时间戳的信号样本，因而可模拟码间干扰等时域损伤。案例电路由外调制 NRZ 的发射机和基于 PIN 光电二极管的接收机组成。搭建时，从元件库中调用相应元件，连接并设置其属性，即可分别构建发射机与接收机模块。随后在链路中插入示波器、频谱分析仪与眼图分析器等分析器，对发射与接收波形进行信号完整性分析。光收发器的完整链路如下图所示：

![transceiver.png](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/optical_transceiver_schematic_diagram.png)

时域仿真需设定时间窗口与采样点数，二者共同决定仿真采样率。为简化参数估计，可直接定义发射端的比特率、每比特采样数与比特序列长度，由 SimWorks Interconnect 自动计算时间窗口、采样率和采样点数。设序列长度为 $L_B$、比特周期为 $T_B$、比特率为 $B_R$、每比特采样数为 $N_{S/B}$，则：

仿真时间窗口为：

$$t_w = L_B·T_B = \frac{L_B}{B_R}$$

仿真采样率为：

$$f_S = \frac{N_{S/B}}{T_B} = N_{S/B}B_R$$

采样点数为：

$$N_S = L_B·N_{S/B} = t_wf_S$$

对于模拟信号，仿真时间窗口可直接定义为：

$$t_w = N_ST_S = \frac{N_S}{f_S}$$

其中 $T_S$ 为采样周期。例如本案例取比特率 $B_R$ 为 2\.5 Gbit/s、序列长度 $L_B$ 为 256 bit 且每比特采样数 $N_{S/B}$  为 64 时，计算可得采样点数 $N_S$ 为 16384，仿真时间窗口 $t_w$ 为 102\.4 ns，仿真采样率 $f_S$ 为 160 GHz。根据仿真输入属性的不同，上述参数可由 SimWorks Interconnect 自动计算。

# 仿真结果

眼图分析器从 Bessel 滤波器输出端口提取信号并生成眼图，用于信号完整性分析。由于发射机输出与接收机输入之间存在传输延迟，眼图分析器以 NRZ 脉冲发生器的原始信号作为参考，估计并补偿该延迟，从而实现采样时刻对齐。信道衰减由衰减器元件模拟，运行脚本文件*transceiver\.msf*以运行仿真并获取不同衰减值下的眼图：

![eye_diagrams.png](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/eye_diagrams_under_different_attenuation.png)

可以看出，衰减增大时，接收端热噪声的影响随之增强，眼图逐渐闭合，信号质量明显劣化。

分析器可插入电路的不同节点，从而详细分析信号从发射机到接收机的演化过程。例如分别在发射机输出、信道之后、接收机输入与滤波器输出处观测时域波形，以定位信号劣化的主要来源。

![signal.png](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/signal_from_transmitter_to_receiver.png)

可以看出，发射机输出处的波形幅度最大、高低电平清晰、边沿陡峭，表明信号在发射端质量良好。经过信道后，衰减器使信号功率下降，波形幅度明显减小，但高低电平仍可分辨、波形形状尚未明显畸变。到达接收机输入端时，信号进一步减弱，而接收机热噪声基本不变，信噪比降低，噪声在波形上的相对起伏增大，高低电平的区分度下降，信号质量明显劣化。最后经滤波器滤波后输出，带外噪声被抑制，信噪比有所回升，波形质量得到改善。由此可见，本链路中信号劣化的主要来源是信道衰减导致的接收功率下降与热噪声影响相对增强，而非发射机本身的输出质量。滤波器则能在一定程度上恢复信号质量。

# 参考文献

[1] J\. Senior, "Optical Fiber Communications: Principles and Practice," 3rd ed\., Pearson Education Limited \(2009\)

