---
title: Volume Holographic Grating
description: A volume holographic grating (VHG) is a diffractive optical element in which a periodic refractive index modulation is recorded in a material such as a photopolymer through the interference of two coherent plane waves. Its refractive index modulation is periodically distributed along the direction of light propagation, and thus it has very high diffraction efficiency as well as wavelength and angular selectivity, and can be widely used in reflective holographic displays, augmented reality (AR) and virtual reality (VR) near-eye displays, automotive head-up displays (HUDs), spectral filtering, and other fields. In this case, a rigorous coupled-wave analysis (RCWA) solver is used to simulate a reflective volume holographic grating. With the layer repetition function, only one period of the refractive index modulation needs to be modeled to equivalently calculate the diffraction characteristics of a 6 μm thick holographic medium.
language: en-US
businessId: volume-holographic-grating
keywords: rigorous coupled-wave analysis (RCWA), volume holographic grating
coverImg: https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/VHG_interference_of_plane_waves.png
updateDate: 2026-11-2 16:31:26
---

# Introduction

A volume holographic grating (VHG) is a diffractive optical element in which a periodic refractive index modulation is recorded in a material such as a photopolymer through the interference of two coherent plane waves. Unlike surface-relief gratings, its refractive index modulation is periodically distributed along the direction of light propagation, and thus it has very high diffraction efficiency as well as wavelength and angular selectivity, and can be widely used in reflective holographic displays, augmented reality (AR) and virtual reality (VR) near-eye displays, automotive head-up displays (HUDs), spectral filtering, and other fields. In this case, a rigorous coupled-wave analysis (RCWA) solver is used to simulate a reflective volume holographic grating. With the layer repetition function, only one period of the refractive index modulation needs to be modeled to equivalently calculate the diffraction characteristics of a 6 μm thick holographic medium.

# Simulation Settings

## Structure Settings

The holographic grating in this case is a photopolymer slab with refractive index $n_0 = 1.5$ and refractive index modulation amplitude $\Delta n = 0.04$. The grating is formed by the interference of two collimated recording beams. As shown in the figure below, the two recording beams enter the medium from opposite sides at 0° and 28° respectively, forming a reflective volume holographic grating, and the recording wavelength is 550 nm. The refractive index distribution in the medium can be described by the following equation:

$$n = n_0+\Delta n × cos(\vec{K}·\vec{r})$$

where the grating vector $\vec{K} = \vec{k_1}-\vec{k_2}$.

![VHG.png](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/VHG_interference_of_plane_waves.png)

From the recording conditions, the grating vector is obtained as:

$$\vec{K} = \vec{k_1}-\vec{k_2} = \frac{2\pi n_0}{\lambda}(\begin{bmatrix}0\\0\\1\end{bmatrix}-\begin{bmatrix}sin(28°)\\0\\-cos(28°)\end{bmatrix})=\frac{2\pi n_0}{\lambda}\begin{bmatrix}-0.4695\\0\\1.8829\end{bmatrix}$$

The corresponding refractive index modulation formula is:

$$n(x,z) = 1.5+0.04×cos(\frac{2\pi × 1.5}{0.55}×(-0.4695x+1.8829z))$$

where x and z are spatial coordinates in the medium in μm.

Since the two recording beams lie in the \(x, z\) plane, the refractive index distribution is independent of y. Accordingly, the periods of the structure in the x and z directions can be derived as:

$$p_x = \frac{2\pi}{|K_x|} = 0.781μm$$

$$p_z = \frac{2\pi}{|K_z|} = 0.1947μm$$

## Solver Settings

The background material refractive index of the RCWA solver is set to 1.5, the simulation domain takes one grating period $p_x$ in the x direction, and the layer repetition function is enabled in the `Interface` tab to repeat the single-period structure along the propagation direction, extending the holographic layer to a thickness of 6 μm. RCWA supports non-integer layer repetition, so target-thickness truncation is used. The incident light wavelength is the recording wavelength of 550 nm, incident along the positive z axis, with the polarization direction along the y axis.

![solver.png](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/VHG_RCWA_solver_settings.png)

# Simulation Results

When the layer repetition function is activated, the RCWA solver does not support viewing refractive index results. After disabling layer repetition, the refractive index results can be viewed in the RCWA solver. Run the script file *VHG\.msf*. The script first starts the RCWA solver and first calculates the refractive index distribution of the holographic layer, as shown in the figure below:

![index.png](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/VHG_RCWA_layer_repetition_index.png)

The results show that the refractive index is sinusoidally modulated around $n_0 = 1.5$, with a modulation amplitude of $\Delta n = 0.04$, consistent with the settings.

In addition, the script then enables the layer repetition function to extend the holographic layer to 6 μm, and scans the diffraction efficiency of the +1 order (R₊₁) on the reflection side at different incidence angles. The results are compared with those of the Kogelnik method \[1\] (an analytical method for solving the VHG response) and those obtained by running the full structure without enabling the layer repetition function. In the Kogelnik method, when the volume holographic grating is lossless (non-absorbing), the diffraction efficiency $\eta$ of a reflective volume holographic grating is \[1\]:

$$\eta = \frac{1}{1+\frac{1-\xi^2/\nu^2}{sinh^2\sqrt{(\nu^2-\xi^2)}}}$$

where $\xi$ is a dimensionless parameter related to the phase mismatch. $\nu$ represents the coupling strength of the grating (parameter definitions are given in Ref. [1] Eq. 56).

![diffraction_efficiencies.png](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Compare_diffraction_efficiencies_of_three_methods.png)

The results show that when the incidence angle of the reconstruction light is close to the Bragg condition in the recording geometry (about 0° or -28°, with the sign depending on the incidence side), about 80% of the energy enters R₊₁ at the design wavelength, reflecting the strong angular selectivity of the volume holographic grating. The calculation results of the layer repetition method agree well with those of direct simulation of the full 6 μm structure and with the Kogelnik analytical model.

By further refining the wavelength and incidence angle scans, a two-dimensional distribution of the R₊₁ diffraction efficiency as a function of wavelength and incidence angle can also be obtained, which can be used to examine the response of the volume holographic grating under different reconstruction conditions.

![2D_Rs_power.png](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/VHG_RCWA_layer_repetition_2D_Rs_power.png)

As can be seen from the figure, the volume holographic grating has strong selectivity for both wavelength and incidence angle. Therefore, a volume holographic grating can achieve highly selective spectral filtering and angular color separation on a single element, which is also the physical basis for its use as a core optical element in fields such as near-eye displays and reflective holographic displays.

# References

1.H. Kogelnik, "Coupled wave theory for thick hologram gratings," Bell Syst. Tech. J. 48, 2909-2947 (1969)