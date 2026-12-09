---
title: Silicon-Based Double-Straight-Waveguide Microring Resonator
description: Integrated photonics has become a key enabling technology in fields such as optical communications, sensing, and signal processing. Among various photonic devices, microring resonators are widely used in applications such as filtering, modulation, and nonlinear optics due to their compact footprint, high quality factor, and excellent wavelength-selective properties. In this case, a microring resonator with a center wavelength of 1.55 μm and a free spectral range (FSR) of 3200 GHz is designed and simulated.
language: en-US
businessId: silicon-based-double-straight-waveguide-microring-resonator
keywords: Microring resonator,Finite-Difference Time-Domain (FDTD),Finite-Difference Eigenmode (FDE),Q analysis,simulation control platform,SOI
coverImg: https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/jpg/ring_fdfp_data_e2_20240304131909A018.jpg
updateDate: 2024-03-01 13:50:01
---

# Preface

Integrated photonics has become a key enabling technology in fields such as optical communications, sensing, and signal processing. Among various photonic devices, microring resonators are widely used in applications such as filtering, modulation, and nonlinear optics due to their compact footprint, high quality factor, and excellent wavelength-selective properties. To achieve the desired spectral response within the target wavelength range, precise parameter optimization and performance prediction are essential during the design stage. In this case, a microring resonator with a center wavelength of $1.55 \mu m$ and a free spectral range (FSR) of $3200 GHz$ is designed and simulated.

![RingResonator_structure](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/RingResonator_structure.png)

This document first uses the `FDE` solver to calculate $n_{eff}$ and $n_g$, and determines an appropriate microring radius accordingly. Then, with the radius fixed, the 2.5D and 3D `FDTD` solvers are respectively used to simulate the resonator, obtaining the transmission spectrum from the input port to the drop port and the Q factor. The results are compared with the 3D FDTD simulation results to verify the design accuracy and the reliability of the simulation methods.

# Simulation Settings

## Device Introduction

The simulation model used in this case is shown in the figure above. The waveguide structure is a $0.4 \mu m \times 0.18 \mu m$ SOI waveguide. The width of the double straight waveguides ($wg_{width}$) is equal to the width of the microring waveguide ($ring_{width}$), and the waveguide gap $gap$ is set to $0.1 \mu m$.

The design requires an FSR of $3200 GHz$ (corresponding to a wavelength spacing of $25.6 nm$) at the center wavelength of $1.55 \mu m$. To meet this requirement, the microring radius $R$ must satisfy both of the following equations:

$$R=\frac{m \lambda}{2\pi n_{eff}},\space R=\frac{c}{2\pi n_g FSR}$$

Here, $n_{eff}$ and $n_g$ are the effective index and group index at $1.55 \mu m$, respectively. The first equation arises from the resonance mode condition of the microring, ensuring that the phase of the optical field satisfies the coherence condition after one round trip in the ring. The second equation comes from the relationship between FSR and ring circumference, ensuring that the resonance spacing meets the design requirements.

![RingResonator_simulation](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/RingResonator_simulation.png)

## Solver Settings

Since silicon is a dispersive medium in the optical band, to ensure the continuity of the material model over the frequency range, the `sampled material data sampling type` in the `FDE` solver should be set to use a polynomial material model to fit the material data.

![FDE_setting](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/RingResonator_FDE_setting.png)

The ring resonator is a high-Q device. To obtain more accurate simulation results, a longer simulation time is required. In this case, the `FDTD` simulation time needs to be set to 10 ps. In the 2.5D FDTD simulation, since the incident source bandwidth is $0.1 \mu m$ and waveguide dispersion must be considered, the `Broad bandwidth` option should be checked in the `2.5D setting` tab. In addition, the `slab position` should be selected at the location of the waveguide. For details, please refer to the instructions in the [2.5D Solver](https://www.simworks.net/zh-CN/knowledge-base/User-Manual_25D-settings) documentation.

![2.5D_setting](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/RingResonator_25D_setting.png)

# Simulation Results

## Effective Index and Group Index

Open the attached _RingResonator_FDE.mpps_ project and run the _RingResonator_FDE.msf_ script. The script will automatically set up the `FDE` solver for mode solving to obtain the effective index and group index at a wavelength of $1.55 \mu m$:

![neff_and_ng](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/RingResonator_neff_and_ng.png)

The calculation results show that the effective index $n_{eff}=1.907$ and the group index $n_g=4.629$. When $m=25$, the radii calculated by the two formulas are the closest to each other, and the ring radius at this time is approximately $3.234 \mu m$.

## Transmission Spectrum at Each Port

After calculating the ring radius using the FDE solver, open the _RingResonator_25d.msf_ script or the _RingResonator_3d.msf_ script and run it. The script will automatically open the corresponding project, set parameters such as the ring radius and port positions, and perform the simulation. The transmission spectra calculated by the two simulation methods are shown below.

It can be seen that in the 2.5D FDTD simulation results, there are four distinct resonance peaks. Among them, the third resonance peak is located at $1.5517 \mu m$, which differs from the design value by about 0.11%, verifying the effectiveness of 2.5D FDTD in rapid modeling and analysis.

![RingResonator_T_2.5D](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/RingResonator_T_25d_new.png)

In the 3D FDTD simulation, there are three resonance peaks, with the central resonance peak located at $1.5495 \mu m$. Compared with the 2.5D simulation result, it is closer to the design value, indicating that 3D FDTD has an advantage in accuracy. Therefore, the following sections will analyze the 3D FDTD simulation results.

![RingResonator_T_3d](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/RingResonator_T_3d.png)

## Electric Field Distribution at Resonant Wavelengths

Based on the resonance peak at the output port, view the data of the FDFP monitor ZX. The electric field intensity at the resonance peak is shown in the right figure below. It is evident that compared to the non-resonant wavelength of $1.54 \mu m$, the field intensity at the resonant wavelength is significantly enhanced.

![ring_fdfp_data_e_3d.png](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/ring_fdfp_data_e2_3d_new.png)

## Quality Factor

The quality factors (Q) of the three resonance peaks are as follows:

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

## Comparison with Theoretical Results

The figure below compares the theoretical spectrum of the $drop$ port at a center wavelength of $1.55 \mu m$ and $FSR=3200 GHz$ with the simulation results. It can be seen that the FSR agrees well with the theoretical value; under the condition of identical structures, the total transmittance obtained by the 3D FDTD simulation is lower, mainly because the 3D simulation introduces more loss factors; while the resonance peak positions in the 2.5D FDTD simulation have a slight shift, because the 2.5D simulation requires the equivalence of 3D materials to 2D materials, and this process introduces a certain approximation error, resulting in a slight difference in the effective optical length compared to the 3D simulation. The precise position of the resonance peak is extremely sensitive to the effective optical length of the ring resonator. In engineering applications, thermal tuners are often used to compensate for the resonance peak position.

![RingResonator_resultcompare](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/RingResonator_resultcompare.png)

# References

[1] Mirza, Asif, et al. "Silicon Photonic Microring Resonators: Design Optimization Under Fabrication Non-Uniformity." Design, Automation and Test in Europe Conference and Exhibition 2020.
[2] Zhou Z P. Silicon Based Optoelectronics. Peking University Press, 2012.
[3] Hammer, Manfred, K. R. Hiremath, and R. Stoffer. "Analytical Approaches to the Description of Optical Microresonator Devices." Aip Conference Proceedings (2004).