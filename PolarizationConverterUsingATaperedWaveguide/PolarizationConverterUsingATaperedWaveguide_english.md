---
title: Polarization Converter Using A Tapered Waveguide
description: The tapered-waveguide-type polarization converter achieves efficient polarization conversion by enabling smooth energy coupling between different polarization modes through a gradually varying waveguide cross-section along the propagation direction. This structure offers advantages such as broad bandwidth, low loss, and high tolerance to fabrication errors, making it widely used in optical communications, polarization multiplexing, and polarization control in silicon photonic chips. In this example, the FDE solver is first used to sweep the waveguide width and analyze the variation of the effective refractive index of the TM1 and TE0 modes, identifying the region where the two modes intersect to guide the design range of the tapered waveguide. Subsequently, the FDTD and EME solvers are employed to perform three-dimensional simulations of the entire structure to calculate the light propagation and polarization conversion efficiency within the tapered waveguide. By comparing the speed and accuracy of the two solvers, the unique advantages of EME in planar waveguide design are validated.
language: en-US
businessId: polarization-converter-using-a-tapered-waveguide
keywords: Finite Difference Time Domain,FDTD,Finite Difference Eigenmode,FDE,Eigenmode Expansion,EME,Polarization Conversion,S parameter
coverImg: https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/pol_converter_cover.jpg
updateDate: 2026-07-07 15:56:23
---

# Preface

Polarization converters are optical devices capable of efficiently transforming the polarization state of incident light from one form (e.g., TM mode) to another (e.g., TE mode). They play an important role in integrated photonics and polarization control applications. Common polarization converter designs include asymmetric waveguide sidewalls, stress-induced birefringence structures, and tapered waveguides with geometrical gradients. Among them, the tapered-waveguide-type polarization converter achieves efficient polarization conversion by enabling smooth energy coupling between different polarization modes through a gradually varying waveguide cross-section along the propagation direction. This structure offers advantages such as broad bandwidth, low loss, and high tolerance to fabrication errors, making it widely used in optical communications, polarization multiplexing, and polarization control in silicon photonic chips.

![pol_converter_structure](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/pol_converter_structure_new.png)

In this example, the `FDE` solver is first used to sweep the waveguide width and analyze the variation of the effective refractive index of the $TM_1$ and $TE_0$ modes, identifying the region where the two modes intersect to guide the design range of the tapered waveguide. Subsequently, the `FDTD` and `EME` solvers are employed to perform three-dimensional simulations of the entire structure to calculate the light propagation and polarization conversion efficiency within the tapered waveguide. By comparing the speed and accuracy of the two solvers, the unique advantages of `EME` in planar waveguide design are validated.

# Simulation settings

## Device Construction

This example employs an SOI tapered rib waveguide structure, as shown in the figure above. The waveguide consists of a glass substrate overlaid with a $0.2\ \mu m$-thick silicon layer, on top of which a $0.2\ \mu m$-high rib is formed. The rib width gradually decreases along the propagation direction, and the values of $W_{in}$ and $W_{out}$ are determined from the `FDE` simulation. The refractive index of the materials are set to $n_{Si}=3.455$ and $n_{SiO_2}=1.445$, consistent with Ref. [^1].

## Source

In the `FDTD` simulation, a `Port` group is used as the source. The model contains two ports, located at the positions of Port 1 and Port 2 shown in the figure below, with Port 1 serving as the input port.

Since this example focuses on the polarization conversion from the $TM_1$ mode to the $TE_0$ mode, the `Mode Selection` option in the port settings is set to `User Select`. The $TM_1$ mode is selected as the input mode at Port 1, while Port 2 is set to detect the $TM_0$, $TE_0$, and $TM_1$ modes in order to analyze the output mode composition.

![pol_converter_simulation](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/pol_converter_simulation.png)

# Simulation results

## Mode Crossing Point

Open the _taper_width_sweep.mpps_ project and run the simulation. Save the first five eigenmodes to the `Modes workspace` to enable mode matching during the subsequent waveguide width sweep. Then run the _taper_width_sweep.msf_ script. The script automatically sweeps the rib width from $3\ \mu m$ down to $0.5\ \mu m$, and records the variation of the effective refractive index ($neff$) of the first five modes with respect to the waveguide width. To remove the contribution of the underlying slab to $neff$ and ensure that the resulting effective index variation reflects only the effect of the rib structure on the mode properties, the obtained $neff$ values are subtracted by the reference value of the slab waveguide (without ribs), $slab_{neff}$ = 2.754047.

![pol_converter_neff](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/pol_converter_neff.png)

The sweep results, as shown in the figure above, indicate that the neff curves of the $TM_1$ and $TE_0$ modes intersect at a waveguide width of approximately $0.9\ \mu m$. This region marks the key width range where mode coupling and polarization conversion occur.

## Mode Conversion Efficiency using FDTD

Based on the `FDE` simulation results, the waveguide width at the input and output ends in the subsequent `FDTD` simulation are set to $W_{in}=1.5\ \mu m$ and $W_{out}=0.8\ \mu m$, respectively. This width range is consistent with the design in reference [^1], ensuring that the tapered waveguide effectively covers the mode crossing region between $TM_1$ and $TE_0$.

At Port 1 (waveguide width $1.5\ \mu m$), the $TM_1$ mode is selected as the input source, while at Port 2 (waveguide width $0.8\ \mu m$), the $TM_0$, $TE_0$, and $TM_1$ modes are selected as the output monitors.

The attached _pol_converter.mpps_ project includes a parameter sweep that varies the taper length ($L_{taper}$).

After the sweep, the $S$-parameters obtained at Port 2 represent the mode conversion efficiencies: $S21$ for the transition from $TM_1$ to $TM_0$, $S31$ for the transition from $TM_1$ to $TE_0$, and $S41$ for the transition from $TM_1$ to $TM_1$.

Since the simulation is computationally intensive, the sweep range in the attached project is set to $L_{taper}=5 - 100\ \mu m$. To provide a more complete view of the mode conversion trend, the results shown in this example extend the sweep range to $L_{taper}=5 - 300\ \mu m$, as illustrated in the figure below.

![pol_converter_efficiency](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/pol_converter_efficiency.png)

The results show that the $TM_1$ mode transfers almost no power to the $TM_0$ mode. As the taper length increases, the $TM_1$ mode gradually converts into the $TE_0$ mode. When the taper is sufficiently long, the $TM_1$ mode can be efficiently converted into the $TE_0$ mode with negligible loss, achieving high polarization conversion efficiency.

## Mode Conversion Efficiency using EME

In the `FDTD`-based calculation above, a sweep over the taper length was performed. To reduce the computational burden, the sweep range in the attached project was set to $L_{taper}=5 - 100\ \mu m$ with 51 points, which corresponds to 51 individual `FDTD` simulations—a time‑consuming process that significantly affects efficiency. Therefore, the Eigenmode Expansion (EME) solver can be utilized instead. The `EME` method is specifically designed for planar waveguide structures and is particularly well‑suited for large‑scale, long‑distance optical propagation simulations.

Open the attached _pol_converter_EME.mpps_ project and run the _Pol_converter_EME.msf_ script. After execution, the script directly plots the mode conversion efficiency for taper lengths ranging from $L_{taper}=5 - 300\ \mu m$, with the entire process taking less than 90 seconds. Compared to the `FDTD` solver, the `EME` solver not only offers significantly faster computation but also achieves high accuracy.

![pol_converter_efficiency](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/pol_converter_efficiency_EME_release_3_6_0.png)

When dealing with large-scale, long-distance optical propagation simulations, the `FDTD` solver is constrained by the Courant stability condition, causing its simulation time to increase rapidly with the structural size. In contrast, the `EME` solver is based on mode‑coupling theory, which efficiently decomposes any arbitrary input field into a linear combination of eigenmodes of the waveguide cross‑section, and solves Maxwell's equations in the frequency domain with appropriate boundary conditions. This approach accurately computes mode coupling and evolution while significantly improving computational efficiency without sacrificing accuracy. Specifically designed for planar waveguide structures, this method has become the preferred tool for simulating the transmission characteristics of complex waveguide systems in the development of integrated optical devices.

# References

[^1]: D. Dai et al, “Mode conversion in tapered submicron silicon ridge optical waveguides”, Optics Express. Vol. 20, No. 12, 2012.
