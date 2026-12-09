---
title: Optical Filters
description: "Optical filters are photonic devices that selectively transmit or block signals based on optical frequency, and they are core components in photonic integrated circuits. Based on their impulse response characteristics, they can be classified into two types: finite impulse response (FIR) and infinite impulse response (IIR). FIR filters have simple structures and linear phase, but achieving sharp roll-off requires multiple cascaded stages. IIR filters, on the other hand, incorporate feedback loops to obtain steeper filtering characteristics with fewer stages, albeit at the cost of nonlinear phase. Both types find extensive applications in wavelength-division multiplexing, sensing, laser frequency stabilization, and other related fields."
language: en-US
businessId: optical-filters
keywords: Interconnect,Optical Filters
coverImg: https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_IIR_schematic_diagram.png
updateDate: 2026-11-10 17:04:40
---

# Preface

Optical filters are core passive devices in photonic integrated circuits, capable of selectively transmitting or blocking signals based on optical frequency\. According to their impulse response characteristics, filters can be classified into two categories: finite impulse response \(FIR\) and infinite impulse response \(IIR\)\. FIR filters, composed of feedforward waveguides, feature simple structures and excellent phase characteristics\. IIR filters, owing to the introduction of feedback loops, can achieve steeper filter edge with fewer stages\. In this case study, following reference \[1\], we combine theoretical formula derivation with circuit\-level simulation to present in detail the calculation process for key parameters of both types of filters, including free spectral range \(FSR\), phase shift, and coupling coefficients, and compare the transmission spectral characteristics under different stage numbers and different response types\.

# Simulation Settings

## FIR Filter

An FIR filter is composed solely of feedforward waveguides, and its impulse response naturally decays to zero within a finite period of time\. A typical structure for implementing FIR filtering functionality adopts a lattice\-type configuration, in which multiple Mach–Zehnder interferometers \(MZIs\) are cascaded\. By precisely controlling the coupling coefficients and phase differences at each stage, the target filtering response can be synthesized\. The figure below shows the circuit configuration of an FIR optical half\-band filter \[1\]:

![FIR_filter](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/circuit_configuration_of_an_FIR_optical_half-band_filter.png)

In the figure, $\Delta{L}$ is the unit path length difference, φ is the phase shift, θ is the power coupling angle, and N is the number of phase shifters\. The figure below shows the corresponding Interconnect schematic diagram for N = 4:

![FIR_Filter_N4](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_Filter_N4_schematic_diagram.png)

## IIR Filter

An IIR filter, in contrast, incorporates feedback loops such as ring waveguides, and its impulse response theoretically continues indefinitely\. To achieve steeper filter roll\-off while reducing the number of cascaded stages required, ring resonators can be introduced as feedback elements on the two arms of the MZI\. The multiple recirculations of light within the rings enhance the frequency selectivity of the filter\. The figure below shows the circuit configuration of an IIR optical half\-band filter \[1\]:

![IIR_filter](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/circuit_configuration_of_an_IIR_optical_half-band_filter.png)

In the figure, M is the number of rings in the upper arm, and N is the number of rings in the lower arm\. The figure below shows the corresponding Interconnect schematic diagram for M = 1 and N = 1:

![IIR_Filter_M1N1](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/IIR_Filter_M1N1_schematic_diagram.png)

# Simulation Results

The FSR of a filter is defined as the frequency interval between adjacent resonant modes, and is expressed as:

$$FSR=\frac{c}{n_g\Delta{L}}$$

where $n_g$ is the group index of the waveguide, and c is the speed of light in vacuum\. The straight waveguide model allows users to set propagation parameters such as loss, effective index, group index, and dispersion at a given center frequency $f_0$, which collectively determine the transfer function of the straight waveguide\. In the absence of loss and dispersion, the transfer function of the straight waveguide can be written as:



$$H(f) = e^{-i\left(\frac{2\pi f_0}{c}n_{eff} + \frac{2\pi}{c} n_g (f-f_0)\right) \cdot \Delta L}$$

The phase shift φ is given by:

$$\varphi = \frac{2\pi f_0}{c} \Delta L \left( n_{eff} - n_g \right)$$

The power coupling coefficient C is:

$$C=sin(\theta)^2$$

For an FIR filter with a given FSR and group index, the specific parameters of each cascaded MZI can be calculated from the above phase shift and coupling parameters\. For an IIR filter, the relevant parameters of its ring waveguides can be calculated accordingly\. In this case study, a total of five groups of half\-band filters are simulated: FIR maximally flat types \(N = 2, 3, 4\), FIR Chebyshev type \(N = 4\), and IIR elliptic type \(M = 1, N = 1\)\. Run the script file *optical_filters.msf* to run the simulation and plot the results. Below are the schematic diagrams of the circuits for each different response type along with the corresponding simulated transmission spectra:

## FIR Maximally Flat Half\-Band Filter \(N = 2\)

Schematic diagram:

![FIR_Filter_N2](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_Filter_N2_schematic_diagram.png)

Simulation results:

![FIR_N2_results](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_N2_simulation_results.png)

## FIR Maximally Flat Half\-Band Filter \(N = 3\)

Schematic diagram:

![FIR_Filter_N3](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_Filter_N3_schematic_diagram.png)

Simulation results:

![FIR_N3_results](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_N3_simulation_results.png)

## FIR Maximally Flat Half\-Band Filter \(N = 4\)

Schematic diagram:

![FIR_Filter_N4](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_Filter_N4_schematic_diagram.png)

Simulation results:

![FIR_N4_results](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_N4_simulation_results.png)

Phase response:

![FIR_N4_angle](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_N4_angle_simulation_results.png)

## FIR Chebyshev Half\-Band Filter \(N = 4\)

Schematic diagram:

![FIR_Filter_N4](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_Filter_N4_schematic_diagram.png)

Simulation results:

![FIR_CN4_results](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_CN4_simulation_results.png)

Phase response:

![FIR_CN4_angle](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/FIR_CN4_angle_simulation_results.png)

## IIR Elliptic Half\-Band Filter \(M = 1, N = 1\)

Schematic diagram:

![IIR_Filter_M1N1](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/IIR_Filter_M1N1_schematic_diagram.png)

Simulation results:

![IIR_M1N1_results](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/IIR_M1N1_simulation_results.png)

Phase response:

![IIR_M1N1_angle](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/IIR_M1N1_angle_simulation_results.png)

A comparison of the simulation results shows that the FIR maximally flat filter has no ripples in the passband\. As the stage number N increases, the transition band gradually narrows and the filtering selectivity is significantly improved, but the device size also increases accordingly\. The FIR Chebyshev filter, with the same number of stages, achieves steeper roll\-off characteristics at the cost of introducing equiripple ripples in the passband\. In contrast, the IIR elliptic filter, using only a two\-stage feedback structure with M = 1 and N = 1, can achieve a filtering edge steepness comparable to that of higher\-order FIR filters, fully demonstrating the advantage of feedback loops in enhancing frequency selectivity; however, its phase response is nonlinear\. In practical design, the appropriate filter type and number of stages should be selected based on the system's specific requirements for passband flatness, transition band steepness, phase linearity, and device size\.

# References

[1] K\. Jinguji and M\. Oguma, "Optical Half\-Band Filters," J\. Lightwave Technol\. 18, 252 \(2000\)

