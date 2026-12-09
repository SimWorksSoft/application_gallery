---
title: Bulls eye aperture
description: The bull’s-eye aperture is a metallic subwavelength optical structure characterized by a central circular hole surrounded by periodically distributed concentric grooves. When incident light illuminates the metal surface, the concentric slits excite surface plasmon polaritons (SPPs) at specific wavelengths, which are re-radiated through the central aperture to the opposite side, resulting in strong transmission and significant field enhancement. In this case study, a bull’s-eye aperture fabricated on a silver film is simulated to demonstrate its characteristic field enhancement and directional radiation effects.
language: en-US
businessId: bulls-eye-aperture
keywords: Finite Difference Time Domain(FDTD),Plasmonics
coverImg: https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Bullseye_Aperture_cover.jpg
updateDate: 2025-10-16 10:07:53
---

# Preface

The bull’s-eye aperture is a metallic subwavelength optical structure characterized by a central circular hole surrounded by periodically distributed concentric grooves. When the incident light illuminates the metallic surface, the concentric grooves scatter the incoming field and couple part of it into surface plasmon polaritons (SPPs) propagating along the surface. The SPPs emitted from different grooves interfere with each other, and when the phase-matching condition is satisfied, they constructively converge at the central aperture, leading to strong local field enhancement and wavelength-selective transmission through the aperture.

This structure has been widely applied in plasmonic sensing, optical coupling devices, and highly directional radiation antennas. In this case study, a bull’s-eye aperture fabricated on a silver film is simulated to demonstrate its characteristic field enhancement and directional radiation effects.

![Bullseye_Aperture_structure](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Bullseye_Aperture_structure.jpg)

# Simulation settings

## Structure

The attached project includes a _bullseye_ structure group used to build the simulation model. The silver film has a thickness of $0.3\ \mu m$, and the central aperture has a radius of $0.15\ \mu m$, fully penetrating the silver layer. Four concentric grooves, each with a depth of $0.06\ \mu m$ and a width of $0.3\ \mu m$, are etched on both the top and bottom surfaces of the silver film. The groove period is $0.6\ \mu m$.

![Bullseye_Aperture_simulation](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Bullseye_Aperture_simulation.png)

## Source

A total-field scattered-field (TFSF) source with a wavelength range of $0.4 - 1\ \mu m$ is used, incident from the bottom surface of the structure. Since the bull’s-eye aperture is non-periodic, PML boundary conditions are applied in both the $X$ and $Y$ directions. Using a conventional plane source would cause diffraction and edge effects near the PML boundaries, preventing ideal plane-wave propagation. The TFSF source effectively eliminates these boundary disturbances and generates a uniform plane-wave field within the structure region.

To obtain an unpolarized result, two orthogonal polarization simulations are typically required. However, due to the central symmetry of the bull’s-eye structure, an equivalent unpolarized far-field pattern can be obtained from a single simulation by summing the result with its transposed counterpart, thereby simplifying the computation.

# Simulation results

To analyze the effect of the bull’s-eye structure on transmission, two simulations are performed: one with concentric grooves and one without. In the _bullseye_ structure group, the variable `make_grooves` can be set to 0 or 1 to conveniently enable or disable the concentric grooves, allowing direct comparison of the transmission characteristics between the two configurations.

## Far field transmission spectrum

The provided _sp_bulleye_analysis.msf_ script automatically performs two simulations: one including the concentric grooves and the other with only the central aperture. The far-field transmission spectra of the two structures are compared and plotted, as shown below.

![transmission_with_grooves](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Bullseye_Aperture_transmission_with_grooves_new.png)
![transmission_no_grooves](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Bullseye_Aperture_transmission_no_grooves_new.png)

When the simulation includes concentric grooves, the transmitted light is primarily concentrated around a wavelength of $0.7\ \mu m$, exhibiting pronounced wavelength selectivity, with a peak transmission of $1.02 \times 10^{-11}$. In contrast, without the grooves, the transmission at the same wavelength is only $1.67 \times 10^{-14}$. This indicates that the presence of the grooves enhances the transmission by approximately three orders of magnitude, clearly demonstrating the field enhancement effect of the bull’s eye aperture at specific wavelengths.

## Far field Angular Distribution

At the wavelength corresponding to the transmission peak, the script further calculates the far-field radiation intensity distribution, as shown below. It can be observed that when concentric grooves are present, the transmitted light is more tightly focused along the optical axis, with a divergence angle of approximately $5 \degree$. In contrast, without grooves, the transmitted light exhibits a much broader angular spread of about $50 \degree$.

![farfield](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Bullseye_Aperture_farfield_distribution_new.png)
