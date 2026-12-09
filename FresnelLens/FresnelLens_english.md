---
title: Fresnel Lens
description:  By employing a distinctive “concentric stepped ring” structure, the Fresnel lens decomposes the continuous surface of a conventional lens into multiple “annular micro-lenses,” each functioning as an independent refracting surface. This design dramatically reduces the lens thickness and mass while maintaining focusing or imaging performance comparable to that of a traditional convex lens. Because of this thin and lightweight architecture, Fresnel lenses are widely used in lighthouse illumination, projection systems, solar concentrators, and compact imaging devices—particularly in applications where high focusing efficiency is required under tight volume and cost constraints. In this case, a 2D FDTD simulation is performed for a Fresnel lens derived from a spherical lens profile, demonstrating its wavefront-shaping capability and characteristic phase behavior.
language: en-US
businessId: fresnel-lens
keywords: Finite Difference Time Domain(FDTD),Diffraction optics,Grating
coverImg: https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FresnelLens_cover.jpg
updateDate: 2025-11-27 14:54:03
---

# Preface
With the development of optical design and engineering applications, there is a growing demand for lightweight, compact lens components that still provide high focusing capability. Traditional convex lenses often become thick, heavy, and expensive to manufacture when designed for short focal lengths and large apertures, making them difficult to use in systems with strict constraints on size, weight, and cost. By employing a distinctive “concentric stepped ring” structure, the Fresnel lens decomposes the continuous surface of a conventional lens into multiple “annular micro-lenses,” each functioning as an independent refracting surface. This design dramatically reduces the lens thickness and mass while maintaining focusing or imaging performance comparable to that of a traditional convex lens. Because of this thin and lightweight architecture, Fresnel lenses are widely used in lighthouse illumination, projection systems, solar concentrators, and compact imaging devices—particularly in applications where high focusing efficiency is required under tight volume and cost constraints.

In this case, a 2D FDTD simulation is performed for a Fresnel lens derived from a spherical lens profile, demonstrating its wavefront-shaping capability and characteristic phase behavior.

# Simulation settings
## Structure
The Fresnel lens used in this case is derived from a simple spherical lens model with a radius of curvature $R=100\ cm$ and an aperture of $4.8\ cm$. The lens material has a refractive index of $n=1.5$ and is placed in air. For a conventional convex lens, the ideal surface profile is:

$$y=\sqrt{R^2-x^2}$$

When light passes through a lens region of height $h$, it acquires an additional phase delay:

$$d\phi=\frac{2\pi}{\lambda}(n_2-n_1)h$$

When $h=\frac{\lambda}{n_2-n_1}$, the phase delay introduced by the lens is exactly $2\pi$, making the optical effect fully equivalent to that before passing through the lens. This allows the continuous lens surface to be compressed into a finite-height concentric ring structure through this “phase wrapping” approach.

For the operating wavelength used in this case ($\lambda=0.5\ \mu m$ ), the corresponding wrapping height is $1\ \mu m$. Based on this, the surface profile of the Fresnel lens in this case can be expressed as:

$$y=mod[R(1-\sqrt{1-\frac{x^2}{R^2}},\ 1\ \mu m)]$$

The *FresnelLens.txt* file provides the point-array data for this surface and can be used to create the structure through the `Import Surface` feature. For details, see [Surface Import](https://officialtest.simworks.net/knowledge-base/User-Manual_create-structure#surface-import).

Because the lens spans $5\ cm$ laterally but has a height of only $1\ \mu m$, it is difficult to visualize clearly in the composite view. Therefore, the figure below shows the index_y distribution at the wavelength of $0.5\ \mu m$, where the constructed lens structure can be clearly seen to match the design.

![index_y](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FresnelLens_index_y_new.png)

# Simulation results

When a plane wave is normally incident on the lens, the wavefront is modulated by the lens and gradually evolves into a spherical-wave profile. The figure below shows the propagation of the electric field component $Ey$, where the initially flat wavefront progressively bends and converges toward the focal point, confirming the focusing capability of the Fresnel lens.

![Ey_propagate](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FresnelLens_Ey_propagate_new.png)

The transmitted field intensity is obtained from the `FDFP` monitor placed behind the lens, as shown below. Due to the discontinuities on the lens surface, sharp lines appear in the field distribution—a typical characteristic of Fresnel lenses.

![Ey_transmission](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FresnelLens_Ey_transmission_new.png)

The phase of the transmitted electric field is shown below. When a discontinuity appears in the lens structure, a characteristic phase jump appears. Overall, the phase curve exhibits a smooth quadratic trend, indicating the spherical wavefront converging toward the focal point.

![Ey_phase](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FresnelLens_Ey_phase_new.png)