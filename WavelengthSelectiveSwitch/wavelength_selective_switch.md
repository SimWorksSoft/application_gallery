---
title: 波长选择开关
description: 波长选择开关（Wavelength Selective Switch，WSS）是一种能够在波分复用系统中对各波长通道进行独立空间路由的关键光器件，广泛应用于可重构光分插复用器及全光网络交换节点中。本案例采用双微环谐振器结构构建2×2波长选择开关，通过仿真分析其在谐振与非谐振状态下的"下载"与"直通"两种工作模式，并进一步探究微环有效折射率调谐对开关传输特性的影响。
language: zh-CN
businessId: wavelength-selective-switch
keywords: Interconnect,波长选择开关
coverImg: https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/wavelength_selective_switch_schematic.png
updateDate: 2026-11-12 09:10:30
---

# 前言

波长选择开关（Wavelength Selective Switch，WSS）是一种能够在波分复用系统中对各波长通道进行独立空间路由的关键光器件，广泛应用于可重构光分插复用器及全光网络交换节点中。与传统波长透明光开关不同，WSS具备波长维度的精细调控能力。本案例基于文献\[1\]以双微环谐振器结构为例，对2×2波长选择开关进行建模与仿真，分析其“下载”与“直通”两种工作模式，并通过调谐微环有效折射率验证开关的可调谐特性。

# 仿真设置

一个基本的2×2波长选择开关由两个硅基微环谐振器及一条交叉硅波导构成\[1\]。该开关具有两种工作状态：其一是“下载”态，此时光信号满足谐振条件，信号耦合进入微环并回传至波导，最终从下载端口输出；其二是“直通”态，此时光信号偏离谐振波长，信号直接沿主波导传输至直通端口输出。下图为该开关的结构设计及其两种工作状态的示意图。

![states](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/wavelength_selective_switch_states.png)

当微环处于谐振状态时，其特性由以下公式描述：

$$L=\frac{\lambda}{n_{eff}}\cdot m$$

$$FSR = \frac{\lambda^2}{n_g \cdot L}$$

$$\varphi = \frac{2\pi}{\lambda} \cdot n_{eff} \cdot L$$

其中，L为微环周长，$n_{eff}$与$n_{g}$分别为波导的有效折射率与群折射率，m为正整数，$\lambda$为谐振波长。FSR表示谐振器的自由光谱范围，$\varphi$表示光在波导介质中传播总长度L后，积累的总相位。

该开关可分解为若干基本单元，其中包括4个光耦合器和4段直波导。其分解结构及Interconnect示意图如下所示：

![schematic](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/wavelength_selective_switch_schematic.png)

# 仿真结果

运行脚本文件*wavelength_selective_switch.msf*，可将ONA的输入1与输入2的传输谱线绘制于同一图中，即可获得下载端口（Out\_1）与直通端口（Out\_2）的传输响应曲线，如下图所示：

![neff2.27](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/wavelength_selective_switch_neff2.27.png)

由传输曲线可见，仅有波长为1550 nm（以及与该中心波长相差整数倍FSR的所有波长）的光信号能够通过下载端口（Out\_1）输出，而其他波长的光信号则被阻断，从直通端口（Out\_2）输出。

为实现开关的可调谐性，可对直波导的有效折射率施加一个微小扰动$\Delta n_{eff}$。有效折射率的细微变化将改变微环的谐振频率，从而引起传输谱线的偏移。下图展示了当外环（即WGD\_2和WGD\_4）的有效折射率从初始值2\.27调节至2\.29时，开关的传输谱线变化情况，其余参数均保持不变。

![neff2.27_2.29](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/wavelength_selective_switch_neff2.27_2.29.png)

# 参考文献

[1] D\. Nikolova, S\. Rumley, N\. Dupuis, and K\. Bergman, "Scaling silicon photonic switch fabrics for data center interconnection networks," Opt\. Express 23, 1159 \(2015\)

