---
title: Wavelength Selective Switch
description: Wavelength Selective Switch is a key optical device capable of independent spatial routing of individual wavelength channels in wavelength-division multiplexing systems, and is widely deployed in reconfigurable optical add-drop multiplexers and all-optical network switching nodes. In this example, a 2×2 wavelength selective switch is constructed using a dual-microring resonator structure. Through simulation, its two operating modes—"drop" and "through"—under resonant and off-resonant conditions are analyzed, and the impact of tuning the microring effective index on the switch transmission characteristics is further investigated.
language: en-US
businessId: wavelength-selective-switch
keywords: Interconnect,Wavelength Selective Switch
coverImg: https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/wavelength_selective_switch_schematic.png
updateDate: 2026-11-12 09:10:30
---

# Preface

Wavelength Selective Switch \(WSS\) is a key optical device capable of independent spatial routing of individual wavelength channels in wavelength\-division multiplexing systems, and is widely deployed in reconfigurable optical add\-drop multiplexers and all\-optical network switching nodes\. Unlike traditional wavelength\-transparent optical switches, WSS offers precise wavelength\-selective control\. In this example, following Ref\. \[1\], a 2×2 wavelength selective switch based on a dual\-microring resonator structure is modeled and simulated\. Its "drop" and "through" operating modes are analyzed, and the tunability of the switch is verified by adjusting the effective index of the microrings\.

# Simulation Settings

A basic 2×2 wavelength selective switch consists of two silicon microring resonators and one crossing silicon waveguide \[1\]\. The switch has two operating states: the "drop" state, in which the optical signal satisfies the resonance condition, is coupled into the microrings and then coupled back to the waveguide, and finally output from the drop port; and the "through" state, in which the optical signal is off\-resonance and passes directly along the main waveguide to the through port\. The figure below shows the schematic of the switch structure and its two operating states\.

![states](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/wavelength_selective_switch_states.png)

When the microrings are in resonance, their characteristics are described by the following equations:

$$L=\frac{\lambda}{n_{eff}}\cdot m$$

$$FSR = \frac{\lambda^2}{n_g \cdot L}$$

$$\varphi = \frac{2\pi}{\lambda} \cdot n_{eff} \cdot L$$

where L is the perimeter of the microring, $n_{eff}$ and $n_{g}$ are the effective index and group index of the waveguide, respectively, m is a positive integer, and $\lambda$ is the resonance wavelength\. FSR denotes the free spectral range of the resonator, and $\varphi$ represents the total phase accumulated by light after propagating through the total length L in the waveguide medium\.

The switch can be decomposed into several basic building blocks, including four optical couplers and four straight waveguide sections\. The exploded view and the Interconnect schematic are shown below:

![schematic](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/wavelength_selective_switch_schematic.png)

# Simulation Results

Run the script file *wavelength_selective_switch.msf* to plot the transmission spectra of ONA input 1 and input 2 in the same figure, thereby obtaining the transmission response curves of the drop port \(Out\_1\) and the through port \(Out\_2\), as shown in the figure below:

![neff2.27](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/wavelength_selective_switch_neff2.27.png)

From the transmission curves, it can be seen that only the optical signal at the wavelength of 1550 nm \(along with all wavelengths that differ from the center wavelength by integer multiples of the FSR\) can be output through the drop port \(Out\_1\), while signals at other wavelengths are blocked and output from the through port \(Out\_2\)\.

To achieve tunability of the switch, a small perturbation $\Delta n_{eff}$ can be applied to the effective index of the straight waveguides\. A slight change in the effective index alters the resonance frequency of the microrings, thereby shifting the transmission spectrum\. The figure below shows the change in the transmission spectra when the effective index of the outer rings \(i\.e\., WGD\_2 and WGD\_4\) is tuned from its initial value of 2\.27 to 2\.29, with all other parameters kept unchanged\.

![neff2.27_2.29](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/wavelength_selective_switch_neff2.27_2.29.png)

# References

[1] D\. Nikolova, S\. Rumley, N\. Dupuis, and K\. Bergman, "Scaling silicon photonic switch fabrics for data center interconnection networks," Opt\. Express 23, 1159 \(2015\)

