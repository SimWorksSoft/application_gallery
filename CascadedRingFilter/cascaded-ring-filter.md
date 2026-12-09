---
title: 级联环形滤波器
description: 级联环形滤波器通过多个谐振器的耦合与干涉，实现窄带选频与宽光谱滤波，是波分复用系统的关键器件。本案例分别构建并联与串联两种耦合结构的仿真链路，具体设计了耦合系数、环周长及连接波导长度等参数，并分析不同级联方式对频谱响应的影响。并联结构可精确合成平坦通带与高抑制度，但对连接波导相位敏感。串联结构紧凑，结合游标效应可扩展自由光谱范围，但需优化环长比以避免双峰。
language: zh-CN
businessId: cascaded-ring-filter
keywords: Interconnect,级联环形滤波器
coverImg: https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Cascaded_Ring_Filter.png
updateDate: 2026-11-10 11:42:32
---

# 前言

级联环形滤波器通过多个环形谐振器沿波导依次耦合，利用谐振峰之间的干涉叠加效应，实现宽通带、大自由光谱范围和高精细度，是密集波分复用系统和片上光信号处理中的关键滤波器件。本案例分别构建并联耦合与串联耦合两种典型级联结构的仿真链路，通过扫描环形谐振器的耦合系数与环周长度，分析不同级联方式对滤波器频谱响应的影响。随后，提取自由光谱范围、1 dB带宽及品质因子等关键性能指标，验证了级联结构在提升滤波性能方面的显著优势，为片上滤波器的设计与优化提供了高效可靠的仿真参考。

# 仿真设置

## 并联耦合结构

并联环形滤波器将多个环形谐振腔并排布置于两条平行的总线波导之间。这种构型的核心优势在于设计自由度大——每个环的耦合系数均可独立设置，因而能够精确合成多种滤波器函数，并且获得极为平坦的通带和较高的带外抑制度。然而，其对连接波导长度的精度极为敏感——如后文分析所示，连接波导长度的微小偏差都会显著劣化滤波响应。N级并联环形滤波器的电路设置如下图所示：

![N_Parallel_filter](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/N-stage_parallel-coupled_ring_filter.png)

其中$L_r$是环的周长，$L_c$是连接波导长度，$K_q$表示环q（1到N）的幂耦合系数。二阶（N=2）并联环形滤波器的Interconnect示意图为：

![Parallel_filter](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/second-order_parallel-coupled_ring_filter.png)

## 串联耦合结构

串联环形滤波器则将谐振腔依次串接在单一波导路径上。其优势首先在于结构紧凑，各环直接级联，省去了较长的连接波导，有利于芯片面积的小型化。更重要的是，通过采用不同周长的谐振腔可在不减小环长（从而避免弯曲损耗增大）的前提下大幅扩展自由光谱范围，这对于需要覆盖宽波长范围的应用非常有利。不过其可能需要仔细设计环长比以避免双峰现象。下图展示了三阶串联环形滤波器的电路设置及相应的Interconnect示意图：

![Serial_filter](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/third-order_serial-coupled_ring_filter.png)

# 仿真结果

## 并联耦合结构

设计滤波器时，首先需要明确两个关键指标：自由光谱范围（FSR）和1 dB带宽（B）\[2\]。FSR由下式决定：

$$FSR = \frac{c}{n_g L_r}$$

其中，$c
$为真空光速，$n_g$为波导的群折射率（该值对环形波导和连接波导均适用）。

接下来，可根据每个谐振器的品质因子（Q值）来计算功率耦合系数\[1\]：

$$K_q = \frac{\pi^2}{2Q_q^2} \left[ \left( 1 + \frac{4Q_q^2}{\pi^2} \right)^{1/2} - 1 \right]$$

$$Q_q = \frac{{FSR}}{B g_q}$$

上式中：

$$g_q = \sqrt{2} \sin\left(\frac{2q-1}{2N}\pi\right)$$

滤波器的主周期性由光在环内绕行产生，其频率间隔即为FSR。与此同时，连接波导（长度$2L_c$）会引入相位延迟，从而形成次级周期性。若令$2L_c=L_r/n_r$（$n_r$为整数），则次级周期恰好是FSR的整数倍，其频率间隔为：

$$\Delta f = \frac{c}{n_g 2L_c}$$

在实际设计中，连接波导长度$L_c$应尽量取为工作频带内四分之一波长的奇数倍；更通用的准则是，$2L_c$应为半波长的较小奇数倍\[2\]：

$$2L_c = \left( n + \frac{1}{2} \right) \frac{\lambda_0}{n_g}$$

式中$\lambda_0$为滤波器设计频率对应的波长。当该条件得到满足时，各谐振腔在谐振频率处的贡献同相叠加，信号即可从下载端口高效输出。

运行脚本文件*Coupled_ring_resonator_filters.msf*以获取仿真结果。下图给出了2至5阶滤波器在两个FSR范围内的频率响应曲线，计算中取FSR/B = 10，且$L_c=\left(L_r/100\right)_{\lambda/4}$（其中下标表示取最接近$L_r/100$的四分之一波长的奇数倍）：

![Filters_2to5](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/orders_2_to_5_filters.png)

下面分别展示了四阶滤波器（FSR = 100 GHz，B = 20 GHz，$L_c=\left(L_r/100\right)_{\lambda/4}$和$\left(L_r/200\right)_{\lambda/4}$）的频率响应周期性。可以看出，$L_c$取值越小，可用的FSR有效范围就越大：

![Lc_FSR](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Lc_FSR.png)

连接波导长度对滤波响应的影响如下图所示。图中以三阶滤波器（FSR/B = 10）为例，比较了三种$L_c$取值下（$L_r/100$、$L_r/10$、$L_r/\pi$）的响应曲线。可以发现，随着$L_c$增大，传输零点逐渐向下载频带靠近，带外抑制度也随之下降\[1\]：

![Lc_Tr_nulls](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Lc_transmission_nulls.png)

最后，我们考察一个四阶滤波器（FSR/B = 30），令连接波导的总长度与环长相等。下图对比了$L_c=L_r/2$和$L_c=(L_r/2)_{\lambda/4}$两种情况。结果显示，后者$L_c$满足四分之一波长奇数倍的条件，但导致$L_c$较大使得抑制度较差；而前者虽然$L_c$取值较小，但是不满足四分之一波长奇数倍的条件，这使得抑制度虽有提升，但下载通带明显展宽：

![Lc_wavelength](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Lc_a_quarter_wavelength.png)

## 串联耦合结构

需要指出的是，FSR与谐振腔长度成反比，因此当环长缩短时，弯曲损耗可能变得不可忽视。一种有效的替代方案是采用游标效应（Vernier effect）来扩展FSR\[3\]。该效应的基本原理是通过调整两个串联谐振器的长度比，来抑制微环中不必要的中间谐振峰，从而获得一个更大的等效FSR。该方案既可应用于并联耦合结构，也可用于串联耦合结构，后者示意如下所示：

![Second_order_filter](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/second-order_serial-coupled_ring_filter.png)

在游标效应下，扩展后的FSR与各谐振器自身FSR满足如下关系\[3\]：

$$FSR_{ex}=m_1FSR_1=m_2FSR_2$$

其中$m_1$和$m_2$为互质整数，下标1和2分别对应环长$L_1$和$L_2$的两个谐振器。两环的长度比由下式确定：

$$\frac{m_2}{m_1}=\frac{L_2}{L_1}$$

扩展FSR也可写作：

$$FSR_{ex}=\frac{(m_2-m_1)FSR_1FSR_2}{FSR_1-FSR_2}$$

特别地，当$m_1-m_2=1$时，由上式可得：

$$FSR_{ex}=\frac{c}{n_{g}(L_1-L_2)}$$

下图给出了一个未优化的二阶串联耦合滤波器响应，其中$m_1=9$、$m_2=7$，可以明显看到双峰（twin peaks）现象和扩展后的FSR\[3\]：

![Twin-peak_phenomenon](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/twin-peak_phenomenon.png)

若令$m_2=m_1-1$，则可消除双峰。下图为优化后的响应曲线，此时$m_1$和$m_2$分别取3和2 \[3\]：

![Optimized](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/twin-peak_phenomenon_optimized.png)

# 参考文献

[1] A\. Melloni, "Synthesis of a parallel\-coupled ring\-resonator filter," Opt\. Lett\. 26, 917 \(2001\)

[2] O\. Schwelb and I\. Frigyes, "A design for a high finesse parallel\-coupled microring resonator filter," Microwave Opt\. Technol\. Lett\. 38, 125 \(2003\)

[3] R\. Boeck, N\. A\. Jaeger, N\. Rouger, and L\. Chrostowski, "Series\-coupled silicon racetrack resonators and the Vernier effect: theory and measurement," Opt\. Express 18, 25151 \(2010\)

