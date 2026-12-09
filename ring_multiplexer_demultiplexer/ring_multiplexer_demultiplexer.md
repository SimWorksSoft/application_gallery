---
title: 环形复用器/解复用器
description: 环形复用器/解复用器是一种基于环形谐振器的光学器件，用于在波分复用系统中实现多波长光信号的合路与分路功能。当宽频光信号沿波导传输时，特定波长的光会与环形谐振器发生谐振，被耦合进环形腔并定向输出至指定端口，从而实现波长选择与分离。反之，该过程可逆，也可将不同波长的光信号依次汇入同一波导，最终在输出端口合成为包含全部波长成分的复合光信号。
language: zh-CN
businessId: ring-multiplexer-demultiplexer
keywords: Interconnect,环形复用器/解复用器,波分复用(WDM)
coverImg: https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Ring_demultiplexer.png
updateDate: 2026-11-9 13:12:41
---

# 前言

随着第五代移动通信及数据中心互联对传输容量的需求呈指数级增长，波分复用（Wavelength Division Multiplexing, WDM）技术已成为提升光纤带宽利用效率的核心手段。在WDM系统中，解复用器负责将多路不同波长的光信号从一根光纤中分离至各自通道，其性能直接决定了整个链路的串扰水平与信道隔离度。环形谐振器凭借其结构紧凑、波长选择性优异、易于集成等优势，被认为是片上WDM解复用器的理想构建单元。通过将多个不同谐振波长的微环以级联方式连接，可实现对多信道信号的逐级下载，从而完成频率域的信道分离。相对应地，复用器则完成逆过程，将多路不同波长的信号合入一根光纤。

本案例分别构建了4信道级联环形谐振器复用/解复用系统。仿真过程中，我们利用光网络分析仪对各下载端口（解复用端）的传输谱进行表征。系统评估了级联结构在信道串扰、通带带宽及相邻信道隔离度等方面的性能。通过对比不同信道间距与品质因子（Q值）的设计参数，验证了级联环形谐振器构成的解复用器在4信道场景下的可行性。

# 仿真设置

## 环形解复用器

级联环形谐振器解复用器的结构如下图所示，由一台四端口光网络分析仪与四个级联的环形谐振器构成。光网络分析仪的输出中心频率为193\.075 THz，扫描范围为2\.56 THz。四个环形谐振器的长度均为60 μm，群折射率均为4\.42。为实现200 GHz信道间隔的波分复用（WDM）解复用功能，各谐振器的谐振频率分别设计为193\.1 THz、193\.3 THz、193\.5 THz 和 193\.7 THz，对应4个标准WDM信道。

![Ring_demultiplexer](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Ring_demultiplexer.png)

## 环形复用器

本系统结构如下图所示，系统以四个 CW Laser 作为光源，以四个环形谐振器作为复用器。四个环形谐振器的参数与环形解复用器的一致。光源的输出频率依次为193\.1 THz、193\.3 THz、193\.5 THz、193\.7 THz。

![Ring_multiplexer](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Ring_multiplexer.png)

# 仿真结果

## 环形解复用器

运行脚本文件*ring\_multiplexer\_demultiplexer\.msf*以绘制每个环形谐振器（光网络分析仪输入1\-4）各下载端口的传输谱，可以生成以下图。

![gain_demultiplexer](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/gain_demultiplexer.png)

仿真重点考察了级联结构在信道串扰、通带带宽及相邻信道隔离度等方面的性能。通过对比不同信道间距与品质因子的设计参数，验证了该方案在4信道场景下的可行性。下面给出各参数的定义及计算结果。

信道串扰定义为目标下载端口内，所有信道的干扰功率与期望信道信号功率之比，通常以分贝表示：

$$XT_{m} = 10 \log_{10} \left( \frac{P_{xt}}{P_{signal}} \right)$$

其中$P_{xt}$是泄露进目标下载端口 m 内的全部干扰功率，$P_{signal}$是信道信号 m 的信号功率。

SimWorks Interconnect 计算结果：

|$XT_1$|$XT_2$|$XT_3$|$XT_4$|
|---|---|---|---|
|\-195 dB|\-20 dB|\-19 dB|\-18 dB|

通带带宽定义为谐振峰功率下降至峰值功率一半（即−3 dB）时所对应的波长或频率宽度，与品质因子的关系：

$$Q = \frac{\lambda_0}{\Delta \lambda_{\text{3dB}}}$$

其中，$λ_0$为谐振中心波长。

SimWorks Interconnect 计算结果：

|$λ_0$|1552\.5 nm|1550\.9 nm|1549\.3 nm|1547\.7 nm|
|---|---|---|---|---|
|$Q$|4827\.5|4832\.5|4837\.5|4842\.5|
|$\Delta \lambda_{\text{3dB}}$|0\.3216 nm|0\.3209 nm|0\.3203 nm|0\.3196 nm|

相邻信道隔离度定义为目标信道峰值功率与相邻信道泄露功率之比，通常以分贝表示：

$$I_{\text{adj}} = 10 \log_{10} \left( \frac{P_{\text{signal}}}{P_{\text{adjacent}}} \right)$$

其中，$ P_{\text{signal}}$为目标信道在自身下载端口处测得的主信号峰值功率，$P_{\text{adjacent}}$为相邻信道在目标下载端口处测得的泄露功率。

SimWorks Interconnect 计算结果：

|信道/相邻信道|信道1/信道2|信道2/信道1|信道3/信道2|信道4/信道3|
|---|---|---|---|---|
|$I_{\text{adj}}$|200 dB|20 dB|20 dB|20 dB|

此外，由自由光谱范围（FSR）计算可知，当前设计方案的自由光谱范围限制了其向8信道扩展的能力。FSR可表达为：

$$FSR = \frac{c}{n_g L}$$

其中 $n_g$ 是群折射率，$L$ 是环周长。

SimWorks Interconnect 仿真结果：

||RING\_1|RING\_2|RING\_3|RING\_4|
|---|---|---|---|---|
|$FSR$|1\.13 THz|1\.13 THz|1\.13 THz|1\.13 THz|

由FSR数据以及相邻信道的频率差（200 GHz）可知，该解复用器最多容纳5信道。若想实现8信道解复用，则需使FSR达到1\.6 THz。

## 环形复用器

脚本将继续运行仿真并绘制光谱仪（OSA\_1）的结果图如下所示：

![gain_demultiplexer](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/gain_multiplexer.png)

从图中可以清晰观察到，四个中心频率分别为 193\.1 THz、193\.3 THz、193\.5 THz 和 193\.7 THz的光信道经过复用器后，均成功传输至光谱仪（OSA\_1）输入端口，各信道峰值保持良好，未出现明显的衰减。




