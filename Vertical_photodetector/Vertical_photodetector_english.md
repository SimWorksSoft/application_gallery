---
title: Vertical Photodetector
description: A vertical photodetector is a core optoelectronic device that converts optical signals into electrical signals. Its typical structure consists of a germanium ( Ge ) absorption layer integrated above a silicon waveguide. Light is vertically coupled from the silicon waveguide into the Ge layer through a tapered coupling structure and absorbed, generating electron-hole pairs, which are separated under the built-in electric field to form a photocurrent. Based on reference [1], this example simulates a vertical Ge-Si photodetector, using the eigenmode expansion (EME) solver to optimize the device dimensions and the finite-difference time-domain (FDTD) solver to calculate parameters such as the photo-generated carrier generation rate.
language: en-US
businessId: vertical-photodetector
keywords: Finite-Difference Time-Domain (FDTD),Eigenmode Expansion (EME),photodetector
coverImg: https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/vertical_photodetector_cover.png
updateDate: 2026-09-21 14:11:54
---

# Preface

A vertical photodetector is a core optoelectronic device that converts optical signals into electrical signals. Its typical structure consists of a germanium ( $\text{Ge}$ ) absorption layer integrated above a silicon ( $\text{Si}$ ) waveguide. Light is vertically coupled from the silicon waveguide into the $\text{Ge}$ layer through a tapered coupling structure and absorbed, generating electron-hole pairs, which are separated under the built-in electric field to form a photocurrent. Compared with traditional surface-incident photodetectors, vertical photodetectors offer advantages such as compatibility with silicon photonic integrated circuits, high absorption efficiency, fast response, and ease of large-scale integration, and have broad application prospects in optical interconnects, optical communications, data centers, and other fields. Based on reference [1], this example simulates a vertical $\text{Ge-Si}$ photodetector, using the eigenmode expansion (EME) solver to optimize the device dimensions and the finite-difference time-domain (FDTD) solver to calculate parameters such as the photo-generated carrier generation rate.

![vpd_structure](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/vpd_structure.png)

# Simulation Settings

## Structure Model

As shown in the figure above, the vertical photodetector consists of six parts: an input waveguide, a tapered waveguide, a $\text{Si}$ waveguide, a $\text{Ge}$ absorption layer, a perfect electric conductor ( $\text{PEC}$ ) layer, and a silicon dioxide ( $\text{SiO}_2$ ) cladding. The incident light is coupled into the $\text{Si}$ waveguide through the input waveguide and the tapered waveguide; above the $\text{Si}$ waveguide is the $\text{Ge}$ absorption layer, which absorbs light and generates electron-hole pairs; a $\text{PEC}$ layer covers the $\text{Ge}$ absorption layer and serves as the cathode electrode, which is treated as an ideal conductor in the optical simulation. The above five structures are all embedded in the $\text{SiO}_2$ cladding.

The device length affects the absorption performance, so the optimal device length needs to be determined. For the FDTD solver, calculating the absorption as a function of length is very time-consuming. Since the $\text{Ge}$ structure is uniform in cross-section along the propagation direction except for the tapered transition region, the EME solver can be used to quickly calculate the optimal device length, as shown in the figure below. The entire structure is divided into four cell groups along the propagation direction. Cell group 2 is the tapered transition region of the $\text{Ge}$ absorption layer, where multiple cells are set to accurately resolve the structural variation, while the other cell groups each contain only one cell.

![vpd_EME_setting](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/vpd_EME_setting.png)

In addition, to reduce the computational cost of the simulation, the tapered waveguide is not included in the EME simulation. Instead, the width of the input waveguide is directly set to the width of the wider end of the taper, which is equivalent to assuming that all the incident light is coupled into the fundamental mode of the wide waveguide after passing through the tapered waveguide. This is an approximation that neglects the coupling of part of the optical power into higher-order modes of the wide waveguide by the tapered waveguide. This is because the EME length sweep mainly focuses on the trend of the total absorbed power in the $\text{Ge}$ absorption layer as a function of device length, rather than the mode in which the light is absorbed. Therefore, neglecting the tapered waveguide effectively reduces the simulation complexity and improves the calculation speed.

# Simulation Results

## EME Optimization of Device Length

Open the attached *vertical_photodetector_EME.mpps* project and run the *vertical_photodetector_EME.msf* script. The script sequentially modifies the length of the fourth cell group in the EME solver, sweeping from $10\ \text{μm}$ to $100\ \text{μm}$ , with a total of 10 points. After each modification, the EME propagation calculation is performed again to extract the refractive index and electric field distribution, calculate the absorbed power density within the $\text{Ge}$ absorption layer, and then integrate over space to obtain the normalized absorbed power. Finally, the script plots the curve of absorbed power versus device length to determine the optimal device length, as shown below.

It can be seen from the figure that when the device length increases from $10\ \text{μm}$ to $50\ \text{μm}$ , the absorbed power rises rapidly from about $0.194$ to about $0.467$ , reaching about $90.6\%$ of the saturation value ( $0.515$ ) . The data show that when the device length is doubled (from $50\ \text{μm}$ to $100\ \text{μm}$ ) , the absorption increases only from $0.467$ to $0.515$ , an increase of less than $0.05$ . From the perspective of FDTD simulation, this small performance improvement is not enough to offset the significant increase in computation time caused by the larger size. Based on the trade-off between computational efficiency and simulation accuracy, the length of the $\text{Ge}$ absorption layer is set to $50\ \text{μm}$ in the subsequent FDTD simulation.

![EME_absorption](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/vpd_EME_absorption.png)

In addition, the absorption saturation value is only $0.515$ , mainly because the discretization accuracy of cell group 2 is relatively low. Cell group 2 is the tapered transition region of the $\text{Ge}$ absorption layer, where only 3 cells are set, which is equivalent to a staircase approximation of the tapered region, resulting in a lower final result. Increasing the number of cells in cell group 2 can effectively increase the absorption saturation value, but this does not affect the overall trend of absorption versus length. Setting the simulation length of the $\text{Ge}$ absorption layer to $50\ \text{μm}$ in FDTD still achieves relatively high absorption while reducing simulation time.

## FDTD Calculation of Photo-Generated Carrier Generation Rate

Open the attached *vertical_photodetector_FDTD.mpps* project. The simulation length of the $\text{Ge}$ absorption layer has been set to $50\ \text{μm}$ based on the EME optimization results. After the simulation is completed, the *Generation_rate* analysis group reads the monitor data, calculates the absorbed power density from the electric field distribution and the material refractive index, and further obtains the photo-generated carrier generation rate. The generation rate is averaged along the propagation direction ( $x$ direction) and saved as a *vpd_generation_rate.mat* file, which can be used for electrical simulation.

The script also calculates key parameters such as the short-circuit current density and the maximum generation rate, and plots the absorption power versus wavelength as well as the spatial distribution of the generation rate on three typical cross-sections, as shown below. At a wavelength of $1.55\ \text{μm}$ , the absorption is about $86.6\%$ , which is close to the absorption ratio obtained from the EME optimization ( $90.6\%$ ) . When the input power is normalized to $1\ \text{W}$ , the total photocurrent generated within the entire simulation volume is $1.08\ \text{A}$ , the short-circuit current density is $2.7 \times 10^{9}\ \text{A/m}^2$ , and the maximum generation rate within the $\text{Ge}$ absorption layer is $9.4 \times 10^{35}\ \text{m}^{-3}\text{s}^{-1}$ .

![FDTD_absorption](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/vpd_FDTD_absorption.png)
![generation_x](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/vpd_generation_x.png)
![generation_y](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/vpd_generation_y.png)
![generation_z](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/vpd_generation_z.png)

The above results show that the spatial distribution of the photo-generated carrier generation rate calculated by FDTD is reasonable, and the absorption spectrum has high absorption efficiency at the operating wavelength, which can provide an accurate carrier generation rate for subsequent electrical simulations.

# References

[1] T. Y. Liow, et al. "Silicon Modulators and Germanium Photodetectors on SOI: Monolithic Integration, Compatibility, and Performance Optimization," *IEEE J. Sel. Top. Quantum Electron.*, 16(1), 307-315 (2010).