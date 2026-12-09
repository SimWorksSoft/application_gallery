---
title: 共振型生物传感光栅
description: 在现代生物传感技术中，基于光学共振结构的传感器因其高灵敏度与无标记检测能力而受到广泛关注。共振型光栅结构作为一种典型的纳米尺度光学元件，能够在外界环境折射率发生微小变化时，通过其反射或透射光谱中的共振峰位移实现高精度检测，这一特性使其在生物分子识别、环境检测与医疗诊断等领域具有重要应用价值。本案例根据 $Cunningham$ 等人的工作[^1]，对一个典型的共振型生物传感光栅进行了建模仿真，并分析了其光学响应特性。
language: zh-CN
businessId: resonant-bio-sensor-grating
keywords: 时域有限差分(FDTD),谐振器,光栅
coverImg: https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/grating_silicon_nitride_cover_new.jpg
updateDate: 2025-12-18 16:51:05
---

# 前言

在现代生物传感技术中，基于光学共振结构的传感器因其高灵敏度与无标记检测能力而受到广泛关注。共振型光栅结构作为一种典型的纳米尺度光学元件，能够在外界环境折射率发生微小变化时，通过其反射或透射光谱中的共振峰位移实现高精度检测，这一特性使其在生物分子识别、环境检测与医疗诊断等领域具有重要应用价值。本案例根据 $Cunningham$ 等人的工作[^1]，对一个典型的共振型生物传感光栅进行了建模仿真，并分析了其光学响应特性。

![grating_silicon_nitride_structure](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/grating_silicon_nitride_structure.png?)

# 仿真设置

## 模型简介

本案例所采用的器件结构如上图所示。基底材料为环氧树脂，其折射率为 $n=1.5$ 。在基底表面构建周期性光栅结构，光栅周期为 $0.55\ \mu m$ ，高度为 $0.2\ \mu m$ ，并在光栅顶部沉积一层厚度为 $0.12\ \mu m$ 的氮化硅薄膜。整个器件结构浸没在水中，在 `FDTD` 仿真中可通过将背景折射率设置为 $1.333$ 来实现该条件。

仿真采用波长范围为 $0.75-0.9\ \mu m$ 的平面波光源，光源沿 $X$ 轴正方向垂直入射至结构表面。在 Z 方向上使用周期边界条件，这样可以只通过一个周期的仿真得到在该方向上无限周期的电磁响应结果。该结构表现出显著的共特性振，其共振模式衰减时间较长，但是共振的能量仅占总能量的极小部分。因此，在仿真设置中需要将自动截至条件设置为 $1e-09$ ，以确保共振过程得到充分收敛。

![grating_silicon_nitride_simulation](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/grating_silicon_nitride_simulation.png?)

# 仿真结果

运行仿真后，光栅结构中电场分量 $Ez$ 随时间的演化如下图所示。可以看到，电场幅值在激励结束后已充分衰减至接近零，表明系统中的共振模式已经完全衰减。这说明仿真时间设置是充足的，监视器所记录的频域结果具有良好的收敛性与可靠性。

![grating_silicon_nitride_Ez](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/grating_silicon_nitride_Ez.png)

在此基础上，运行附件中的 _grating_silicon_nitride.msf_ 脚本，绘制出器件的反射率（ $R$ ）、透射率（ $T$ ）以及吸收率（ $A$ ）随波长变化的光谱，结果如下图所示。在波长约为 $0.837\ \mu m$ 处出现一个明显而尖锐的共振峰，此时反射率接近 $1$ ,入射光几乎完全被反射，而透射率与吸收率均降至极低水平，表明该结构在该波长处激发了强烈的共振模式。

![grating_silicon_nitride_ART](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/grating_silicon_nitride_ART_new.png)

仅绘制反射光谱，如下图所示。可以看到，仿真结果与 _Cunningham_ 等人[^1]文献中 _figure 3_ 所展示的实验结果几乎相同。这些小差异可能源于实际材料折射率与模拟中使用数值的差异，以及器件制造过程中的制造缺陷。

![grating_silicon_nitride_R](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/grating_silicon_nitride_R_new.png)

为评估谐振生物传感光栅的折射率传感性能，在实际传感器性能表征中，通常需要对多种生物溶液或不同折射率条件进行扫描，并通过多点拟合获得传感器的平均灵敏度。本案例在仿真中将 `FDTD` 的背景折射率由水替换为生理盐水（ $n=1.3345$ ），仅用于展示该评估方法。

传感器的频率灵敏度定义为：

$$ S_f=\frac{\Delta f}{\Delta n}\ (GHz/RIU) $$

其中 RIU（Refractive Index Unit，折射率单位）为量化光学传感器灵敏度时折射率变化的常规单位。

运行 _grating_silicon_nitride.msf_ 脚本后，该谐振生物传感光栅的灵敏度将自动输出至脚本行命令窗口中，结果如下所示：

```msf
The frequency sensitivity of the sensor is 42762.1 GHz/RIU
```

结果表明，当周围介质折射率升高时，共振峰发生红移，对应的频率灵敏度为 $42762.1 GHz/RIU$ ，说明该共振模式对环境折射率变化具有高度敏感性。

# 参考文献

[^1]: Cunningham et al,. "A plastic colorimetric resonant optical biosensor for multiparallel detection of label-free biochemical interactions", Sensors and Actuators, B, 85, 219-226 (2002)
