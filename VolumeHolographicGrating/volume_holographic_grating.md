---
title: 体积全息光栅
description: 体积全息光栅（volume holographic grating，VHG）是一种衍射光学元件，其内部通过两束相干平面波的干涉，在光聚合物等材料中记录出周期性的折射率调制。其折射率调制沿光的传播方向周期性分布，因而具有很高的衍射效率与波长、角度选择性，可广泛应用于反射式全息显示、增强现实（AR）与虚拟现实（VR）近眼显示、汽车抬头显示（HUD）以及光谱滤波等领域。本案例利用严格耦合波分析（RCWA）求解器仿真了一种反射式体积全息光栅，借助层重复功能仅对一个周期的折射率调制建模即可等效计算 6 μm 厚全息介质的衍射特性。
language: zh-CN
businessId: volume-holographic-grating
keywords: 严格耦合波分析(RCWA),体积全息光栅
coverImg: https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/VHG_interference_of_plane_waves.png
updateDate: 2026-11-2 16:31:26
---

# 前言

体积全息光栅（volume holographic grating，VHG）是一种衍射光学元件，其内部通过两束相干平面波的干涉，在光聚合物等材料中记录出周期性的折射率调制。与表面浮雕光栅不同，其折射率调制沿光的传播方向周期性分布，因而具有很高的衍射效率与波长、角度选择性，可广泛应用于反射式全息显示、增强现实（AR）与虚拟现实（VR）近眼显示、汽车抬头显示（HUD）以及光谱滤波等领域。本案例利用严格耦合波分析（RCWA）求解器仿真了一种反射式体积全息光栅，借助层重复功能仅对一个周期的折射率调制建模即可等效计算 6 μm 厚全息介质的衍射特性。

# 仿真设置

## 结构设置

本案例的全息光栅为折射率$n_0 = 1.5$、折射率调制幅度$\Delta n = 0.04$的光聚合物平板，光栅由两束准直记录光束干涉形成。如下图所示，两束记录光在介质内分别以 0° 与 28° 自介质两侧相向入射，形成反射式体积全息光栅，记录波长为 550 nm。介质内的折射率分布可由以下方程描述：

$$n = n_0+\Delta n × cos(\vec{K}·\vec{r})$$

其中光栅矢量$\vec{K} = \vec{k_1}-\vec{k_2}$。

![VHG.png](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/VHG_interference_of_plane_waves.png)

由记录条件可得光栅矢量为：

$$\vec{K} = \vec{k_1}-\vec{k_2} = \frac{2\pi n_0}{\lambda}(\begin{bmatrix}0\\0\\1\end{bmatrix}-\begin{bmatrix}sin(28°)\\0\\-cos(28°)\end{bmatrix})=\frac{2\pi n_0}{\lambda}\begin{bmatrix}-0.4695\\0\\1.8829\end{bmatrix}$$

相应的折射率调制公式为：

$$n(x,z) = 1.5+0.04×cos(\frac{2\pi × 1.5}{0.55}×(-0.4695x+1.8829z))$$

其中 x 和 z 为介质内以 μm 为单位的空间坐标。

由于两束记录光位于 \(x, z\) 平面内，折射率分布与 y 无关。据此可推得结构在 x 与 z 方向上的周期分别为：

$$p_x = \frac{2\pi}{|K_x|} = 0.781μm$$

$$p_z = \frac{2\pi}{|K_z|} = 0.1947μm$$

## 求解器设置

RCWA 求解器的背景材料折射率设为 1\.5，仿真域在 x 方向取一个光栅周期 $p_x$，并在`Interface`选项卡中启用层重复功能，把单周期结构沿传播方向重复，使全息层扩展到 6 μm 厚。RCWA支持不是整数的层重复，因此采用目标厚度截断。入射光波长为记录波长 550 nm，沿 z 轴正方向入射，偏振方向沿 y 轴。

![solver.png](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/VHG_RCWA_solver_settings.png)

# 仿真结果

当层重复功能激活时，RCWA 求解器不支持查看折射率结果。关闭层重复后，可在 RCWA 求解器中查看折射率结果。运行脚本文件*VHG\.msf*，脚本先启动 RCWA 求解器，首先计算全息层的折射率分布，如下图所示：

![index.png](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/VHG_RCWA_layer_repetition_index.png)

结果显示，折射率在$n_0 = 1.5$附近呈正弦调制，调制幅度$\Delta n = 0.04$，与设定相符。

此外，脚本再启用层重复功能，把全息层扩展到 6 μm 后，扫描不同入射角下，反射侧 +1 级（R₊₁）的衍射效率。并与 Kogelnik 方法 \[1\]（一种求解 VHG 响应解析解的方法）和不启用重复层功能来运行完整结构所得的结果进行对比。在Kogelnik 方法中，当体积全息光栅是无损（无吸收）时，反射式体积全息光栅的衍射效率$\eta$为 \[1\]：

$$\eta = \frac{1}{1+\frac{1-\xi^2/\nu^2}{sinh^2\sqrt{(\nu^2-\xi^2)}}}$$

其中 $\xi$ 是一个无量纲参数，与相位失配量相关。$\nu$ 代表光栅的耦合强度（参数定义见文献 [1] Eq.56）。

![diffraction_efficiencies.png](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Compare_diffraction_efficiencies_of_three_methods.png)

结果显示，当再现光的入射角接近记录几何中的布拉格条件时（约 0° 或 -28°，符号视入射侧而定），设计波长下约 80% 的能量进入 R₊₁，体现出体积全息光栅强烈的角度选择性。把层重复方法的计算结果，与对完整 6 μm 结构直接仿真的结果以及 Kogelnik 解析模型相比，三者吻合良好。

进一步细化波长与入射角扫描，还能得到 R₊₁ 的衍射效率随波长和入射角变化的二维分布，用来考察体积全息光栅在不同再现条件下的响应。

![2D_Rs_power.png](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/VHG_RCWA_layer_repetition_2D_Rs_power.png)

从图中可以看出，体积全息光栅对波长和入射角均具有强选择性。因此，体积全息光栅可以在单一元件上实现高选择性的光谱滤波与角度分色，这也是其在近眼显示和反射式全息显示等领域中作为核心光学元件的物理基础。

# 参考文献

1.H. Kogelnik, "Coupled wave theory for thick hologram gratings," Bell Syst. Tech. J. 48, 2909-2947 (1969)



