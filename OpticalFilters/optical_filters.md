---
title: 光学滤波器
description: 光学滤波器是依据光频率选择性透过或阻挡信号的光子器件，是光子集成电路的核心元件。根据冲激响应特性，可分为有限脉冲响应（FIR）和无限脉冲响应（IIR）两类：FIR结构简单、相位线性，但实现陡峭边缘需要多级级联；IIR引入反馈环路，以更少级数获得更陡滤波特性，但相位呈非线性。两者在波分复用、传感、激光稳频等领域有广泛应用。
language: zh-CN
businessId: optical-filters
keywords: Interconnect,光学滤波器
coverImg: https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_IIR_schematic_diagram.png
updateDate: 2026-11-10 17:04:40
---

# 前言

光学滤波器是光子集成电路中的核心无源器件，能够依据光的频率选择性地透过或阻挡信号。根据冲激响应特性，滤波器可分为有限脉冲响应（FIR）与无限脉冲响应（IIR）两类：FIR滤波器由前馈波导构成，结构简单且相位特性优良；IIR滤波器因引入反馈环路，能够以更少级数实现更陡峭的滤波边缘。本案例依据参考文献\[1\]通过理论公式推导与电路级仿真相结合的方式，详细展示了两类滤波器的自由光谱范围（FSR）、相移、耦合系数等关键参数的计算过程，并对比了不同级数及不同响应类型下的透射光谱特性。

# 仿真设置

## FIR滤波器

FIR滤波器仅由前馈波导构成，其脉冲响应在有限时间内会自然衰减至零。实现FIR滤波功能的一种典型结构是采用晶格型配置，即将多个马赫\-曾德尔干涉仪（MZI）进行级联，通过对各级耦合系数和相位差的精确控制来合成目标滤波响应。下图给出了FIR光学半带滤波器\[1\]的电路配置：

![FIR_filter](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/circuit_configuration_of_an_FIR_optical_half-band_filter.png)

图中，$\Delta{L}$为单位路径长度差，φ为相移量，θ为功率耦合角，N为相移器的个数。下图给出了N=4时对应的Interconnect示意图：

![FIR_Filter_N4](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_Filter_N4_schematic_diagram.png)

## IIR滤波器

IIR滤波器则包含环形波导等反馈回路，其脉冲响应在理论上无限延续。为了获得更加陡峭的滤波边缘，同时减少所需的级联级数，可以在MZI的两臂上引入环形谐振器作为反馈单元，利用光在环内的多次循环来增强滤波器的频率选择性。下图给出了IIR光学半带滤波器\[1\]的电路配置：

![IIR_filter](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/circuit_configuration_of_an_IIR_optical_half-band_filter.png)

图中，M为上臂环数，N为下臂环数。下图给出了M=1、N=1时对应的Interconnect示意图：

![IIR_Filter_M1N1](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/IIR_Filter_M1N1_schematic_diagram.png)

# 仿真结果

滤波器的FSR定义为相邻谐振模式之间的频率间隔，其表达式为：

$$FSR=\frac{c}{n_g\Delta{L}}$$

其中，$n_g$为波导的群折射率，c为真空中的光速。直波导模型允许用户在给定中心频率$f_0$处设置损耗、有效折射率、群折射率及色散等传播参数，这些参数共同决定了直波导的传递函数。在不考虑损耗和色散的情况下，直波导的传递函数可写为：



$$H(f) = e^{-i\left(\frac{2\pi f_0}{c}n_{eff} + \frac{2\pi}{c} n_g (f-f_0)\right) \cdot \Delta L}$$

相移量φ由下式给出：

$$\varphi = \frac{2\pi f_0}{c} \Delta L \left( n_{eff} - n_g \right)$$

功率耦合系数C为：

$$C=sin(\theta)^2$$

对于给定FSR和群折射率的FIR滤波器，可由上述相移量及耦合参数计算出各级联MZI的具体参数。对于IIR滤波器，则可计算其中环形波导的相关参数。本案例分别仿真了FIR最大平坦型（N=2、3、4）、FIR切比雪夫型（N=4）以及IIR椭圆型（M=1，N=1）共五组半带滤波器。运行脚本文件*optical_filters.msf*以运行仿真并绘制结果图。下面给出各不同响应类型电路的示意图及对应的仿真透射光谱：

## FIR最大平坦型半带滤波器（N=2）

示意图：

![FIR_Filter_N2](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_Filter_N2_schematic_diagram.png)

仿真结果：

![FIR_N2_results](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_N2_simulation_results.png)

## FIR最大平坦型半带滤波器（N=3）

示意图：

![FIR_Filter_N3](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_Filter_N3_schematic_diagram.png)

仿真结果：

![FIR_N3_results](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_N3_simulation_results.png)

## FIR最大平坦型半带滤波器（N=4）

示意图：

![FIR_Filter_N4](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_Filter_N4_schematic_diagram.png)

仿真结果：

![FIR_N4_results](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_N4_simulation_results.png)

相位响应：

![FIR_N4_angle](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_N4_angle_simulation_results.png)

## FIR切比雪夫型半带滤波器（N=4）

示意图：

![FIR_Filter_N4](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_Filter_N4_schematic_diagram.png)

仿真结果：

![FIR_CN4_results](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_CN4_simulation_results.png)

相位响应：

![FIR_CN4_angle](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_CN4_angle_simulation_results.png)

## IIR椭圆型半带滤波器（M=1，N=1）

示意图：

![IIR_Filter_M1N1](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/IIR_Filter_M1N1_schematic_diagram.png)

仿真结果：

![IIR_M1N1_results](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/IIR_M1N1_simulation_results.png)

相位响应：

![IIR_M1N1_angle](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/IIR_M1N1_angle_simulation_results.png)

对比仿真结果可知：FIR最大平坦型滤波器的通带内无纹波，且随着级数N的增加，过渡带逐渐变窄，滤波选择性显著提升，但器件尺寸也相应增大；FIR切比雪夫型滤波器在相同级数下以通带内引入等纹波为代价，换取了更陡峭的滚降特性；而IIR椭圆型滤波器仅用M=1、N=1两级反馈结构即可获得与高阶FIR相当的滤波边缘陡度，充分体现了反馈环路在提升频率选择性方面的优势，但其相位响应呈非线性。在实际设计中，需根据系统对通带平坦度、过渡带陡度、相位线性和器件尺寸的不同要求，选择合适的滤波器类型与级数。

# 参考文献

[1] K\. Jinguji and M\. Oguma, "Optical Half\-Band Filters," J\. Lightwave Technol\. 18, 252 \(2000\)

