---
title: 硅基双直波导微环谐振腔
description: 集成光子学已成为光通信、传感和信号处理等领域的重要支撑技术。在众多光子器件中，环形谐振器因其结构紧凑、品质因数高以及优异的波长选择特性，被广泛应用于滤波、调制和非线性光学等场景。本案例设计仿真了一个中心波长为1.55 um，自由频谱宽度（Free Spectral Range, FSR）为3200GHz的环形谐振器。
language: zh-CN
businessId: silicon-based-double-straight-waveguide-microring-resonator
keywords: 微环谐振腔,时域有限差分(FDTD),有限本征模式(FDE),Q分析,仿真控制平台,SOI
coverImg: https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/jpg/ring_fdfp_data_e2_20240304131909A018.jpg
updateDate: 2024-03-01 13:50:01
---

# 前言

集成光子学已成为光通信、传感和信号处理等领域的重要支撑技术。在众多光子器件中，环形谐振器因其结构紧凑、品质因数高以及优异的波长选择特性，被广泛应用于滤波、调制和非线性光学等场景。为了在目标波长范围内获得理想的谱响应，设计阶段必须进行精确的参数优化与性能预测。本案例设计仿真了一个中心波长为 $1.55 \mu m$,自由频谱宽度（Free Spectral Range, FSR）为 $3200GHz$ 的环形谐振器。

![RingResonator_structure](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/RingResonator_structure.png)

本文将首先利用 `FDE` 求解器计算 $n_{eff}$ 和 $n_g$，并据此选择合适的微环半径。随后，在已确定半径的条件下，分别采用 2.5D 以及 3D 的 `FDTD` 求解器对该谐振器进行仿真，获得从输入端口耦合至 $drop$ 端口的透射谱及 $Q$ 值，并将结果与 3D FDTD 仿真结果进行对比，以验证设计的准确性与仿真方法的可靠性。

# 仿真设置

## 模型简介

本案例采用的仿真模型如上图，波导结构为 $0.4 \mu m \times 0.18 \mu m$ 的 SOI 波导。双直波导宽度 $wg_{width}$ 与微环波导宽度 $ring_{width}$ 相等，波导间距 $gap$ 设置为 $0.1 \mu m$。

设计要求在中心波长 $1.55\mu m$ 处，谐振峰之间的距离（FSR）达到 $3200GHz$ （对应的波长间隔为 $25.6 nm$ ）。为了满足这一条件，微环半径 $R$ 需要同时满足以下两个公式

$$R=\frac{m \lambda}{2\pi n_{eff}},\space R=\frac{c}{2\pi n_g FSR}$$

其中， $n_{eff}$、 $n_g$ 分别为 $1.55\mu m$ 的波长下的有效折射率与群折射率。第一个公式源于微环谐振的模式条件，保证光场在环内传播一周后相位满足相干条件；第二个公式来源于 FSR 与环长的关系，确保谐振峰间距满足设计要求。

![RingResonator_simulation](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/RingResonator_simulation.png)

## 求解器设置

由于硅材料在光学波段为色散介质，为保证材料模型在频率范围内的连续性，需要在`FDE`求解器中将`sampled material data sampling type`设置为使用多项式材料模型拟合材料数据。

![FDE_setting](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/RingResonator_FDE_setting.png)

环形谐振器是一种高 Q 值的器件，为了得到更准确的仿真结果，需要较长的仿真时间，本案例中需要将 `FDTD` 仿真时间设置为 10 ps。在 2.5D FDTD 仿真中，由于入射光源带宽为 $0.1\mu m$，且需考虑波导色散，应在`2.5D setting`选项卡中勾选`Broad bandwidth`。此外，`slab position`应当选择波导所在的位置，具体可参考[2.5D 求解器](https://www.simworks.net/zh-CN/knowledge-base/User-Manual_25D-settings)中的说明。

![2.5D_setting](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/RingResonator_25D_setting.png)

# 仿真结果

## 有效折射率与群折射率

打开附件中的 _RingResonator_FDE.mpps_ 工程，运行 _RingResonator_FDE.msf_ 脚本可自动设置 `FDE` 求解器进行模式求解，得到 $1.55\mu m$ 波长下的有效折射率和群折射率：

![neff_and_ng](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/RingResonator_neff_and_ng.png)

计算结果表明，有效折射率 $n_{eff}=1.907$，群折射率 $n_g=4.629$。当 $m=25$ 时，两公式计算的半径最为接近，此时圆环半径约为 $3.234 \mu m$。

## 各端口透射谱

在利用 FDE 求解器算出圆环半径后，打开 _RingResonator_25d.msf_ 脚本或 _RingResonator_3d.msf_ 脚本并运行，脚本会自动打开相应工程，对圆环半径及端口位置等参数进行设置并仿真。两种仿真方法计算出的透射谱结果如下。

可以看到，在 2.5D FDTD 的仿真结果中，存在四个明显的谐振峰。其中，第三个谐振峰位于 $1.5517\mu m$，与设计值相差约 0.11%，验证了 2.5D FDTD 在快速建模和分析中的有效性。

![RingResonator_T_2.5D](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/RingResonator_T_25d_new.png)

在 3D FDTD 仿真中，存在三个谐振峰，中心谐振峰位于 $1.5495\mu m$，相比 2.5D 仿真结果更接近设计值，说明 3D FDTD 在准确性上具有优势。因此，下文将对 3D FDTD 的仿真结果进行分析。

![RingResonator_T_3d](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/RingResonator_T_3d.png)

## 共振波长下的电场分布

根据输出端口的共振峰，查看 FDFP monitor ZX 的数据。共振峰处的电场强度如下图右所示。很明显，相对于非共振波长 $1.54 \mu m$，共振波长的场值明显增强。

![ring_fdfp_data_e_3d.png](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/ring_fdfp_data_e2_3d_new.png)

## 品质因子

三个谐振峰的品质因子（Q）如下：

```
Resonance 1:
    frequency = 196.708 THz, or 1524.05 nm
    Q = 1370.80 +/- 123.5
Resonance 2:
    frequency = 193.477 THz, or 1549.50 nm
    Q = 1036.74 +/- 69.51
Resonance 3:
    frequency = 190.229 THz, or 1575.95 nm
    Q = 789.26 +/- 39.61
```

## 与理论结果对比

下图给出了中心波长 $1.55\mu m$， $FSR=3200GHz$ 时， $drop$ 端口的理论频谱与仿真结果对比。可以看到，FSR 与理论值吻合良好；在结构一致的情况下，3D FDTD 仿真得到的总透射率较低，主要由于三维仿真引入了更多损耗因素；而 2.5D FDTD 仿真谐振峰的位置存在轻微偏移，是因为 2.5D 仿真中需要将 3D 材料等效为 2D 材料，这一过程会引入一定的近似误差，导致有效光学长度与 3D 仿真略有差异。共振峰的精确位置对环形谐振器的有效光学长度极为敏感，在工程应用中，常用热调谐器对谐振峰位置进行补偿。

![RingResonator_resultcompare](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/RingResonator_resultcompare.png)

# 参考文献

[1] Mirza, Asif , et al. "Silicon Photonic Microring Resonators: Design Optimization Under Fabrication Non-Uniformity." Design, Automation and Test in Europe Conference and Exhibition 2020.
[2] 周治平. 硅基光电子学. 北京大学出版社, 2012.
[3] Hammer, Manfred , K. R. Hiremath , and R. Stoffer . "Analytical Approaches to the Description of Optical Microresonator Devices." Aip Conference Proceedings (2004).
