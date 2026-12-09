---
title: Cascaded Ring Filter
description: Cascaded ring resonator filters achieve narrowband frequency selection and broadband spectral filtering through the coupling and interference of multiple resonators, making them a key component in wavelength-division multiplexing systems. This case study builds simulation links for both parallel-coupled and serial-coupled configurations, with specific design of parameters such as coupling coefficients, ring circumferences, and connecting waveguide lengths. The impact of different cascade schemes on the spectral response is analyzed. The parallel-coupled structure can precisely synthesize a flat passband and high out-of-band rejection, but is sensitive to the phase of the connecting waveguides. The serial-coupled structure is compact and can extend the free spectral range through the Vernier effect, though the ring length ratio must be optimized to avoid twin peaks.
language: en-US
businessId: cascaded-ring-filter
keywords: Interconnect,Cascaded Ring Filter
coverImg: https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Cascaded_Ring_Filter.png
updateDate: 2026-11-10 11:42:32
---

# Preface

Cascaded ring filters, where multiple ring resonators are sequentially coupled along a waveguide, leverage the interference and superposition effects between resonant peaks to achieve a broad passband, large free spectral range, and high finesse\. They are key filtering components in dense wavelength\-division multiplexing systems and on\-chip optical signal processing\. This case study builds simulation links for two typical cascade configurations—parallel\-coupled and serial\-coupled structures—and analyzes the impact of different cascade schemes on the spectral response by sweeping the coupling coefficients and ring circumferences of the ring resonators\. Subsequently, key performance metrics such as free spectral range, 1 dB bandwidth, and quality factor are extracted, verifying the significant advantages of cascaded structures in enhancing filtering performance\. This provides an efficient and reliable simulation reference for the design and optimization of on\-chip filters\.

# Simulation Settings

## Parallel\-Coupled Structure

A parallel\-coupled ring filter places multiple ring resonators side by side between two parallel bus waveguides\. The key advantage of this configuration lies in its large design freedom—the coupling coefficient of each ring can be set independently, allowing for precise synthesis of various filter functions, as well as an extremely flat passband and high out\-of\-band rejection\. However, it is highly sensitive to the precision of the connecting waveguide lengths—as shown in the analysis below, even small deviations in the connecting waveguide lengths can significantly degrade the filtering response\. The circuit setup for an N\-stage parallel\-coupled ring filter is illustrated in the following figure:

![N_Parallel_filter](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/N-stage_parallel-coupled_ring_filter.png)

where $L_r$ is the circumference of the ring, $L_c$ is the connecting waveguide length, and $K_q$ represents the power coupling coefficient for ring q \(1 to N\)\. The INTERCONNECT schematic diagram for a second\-order \(N=2\) parallel\-coupled ring resonator optical filter is:

![Parallel_filter](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/second-order_parallel-coupled_ring_filter.png)

## Serial\-Coupled Structure

A serial\-coupled ring filter places the resonators in sequence along a single waveguide path\. Its advantages lie first in its compact structure—the rings are cascaded directly without the need for long connecting waveguides, which is beneficial for chip\-area miniaturization\. More importantly, by using resonators with different circumferences, the free spectral range can be significantly extended without reducing the ring length \(thus avoiding increased bending loss\), which is highly advantageous for applications that require coverage over a broad wavelength range\. However, careful design of the ring length ratio may be required to avoid twin\-peak phenomena\. The figure below shows the circuit setup for a third\-order serial\-coupled ring filter and the corresponding INTERCONNECT schematic diagram:

![serial_filter](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/third-order_serial-coupled_ring_filter.png)

# Simulation Results

## Parallel\-Coupled Structure

When designing the filter, two key specifications must first be defined: the free spectral range \(FSR\) and the 1 dB bandwidth \(B\) \[2\]\. The FSR is determined by the following equation:

$$FSR = \frac{c}{n_g L_r}$$

where $c
$ is the speed of light in a vacuum, and $n_g$ is the group index of the waveguide \(which applies to both the ring waveguides and the connecting waveguides\)\.

Next, the power coupling coefficients can be calculated from the quality factor \(Q factor\) of each resonator \[1\]:

$$K_q = \frac{\pi^2}{2Q_q^2} \left[ \left( 1 + \frac{4Q_q^2}{\pi^2} \right)^{1/2} - 1 \right]$$

$$Q_q = \frac{{FSR}}{B g_q}$$

where:

$$g_q = \sqrt{2} \sin\left(\frac{2q-1}{2N}\pi\right)$$

The main periodicity of the filter arises from the signal circulating around the rings, with the frequency spacing given by the FSR\. Meanwhile, the connecting waveguides \(of length $2L_c$\) introduce a phase delay that creates a secondary periodicity\. By setting $2L_c=L_r/n_r$ \(where $n_r$ is an integer\), this secondary periodicity becomes an exact integer multiple of the FSR, with a frequency spacing of:

$$\Delta f = \frac{c}{n_g 2L_c}$$

In practice, the connecting waveguide length $L_c$ should be chosen as close as possible to an odd multiple of a quarter\-wavelength over the operating frequency band\. A more general design rule is that $2L_c$ should be a small odd multiple of a half\-wavelength \[2\]:

$$2L_c = \left( n + \frac{1}{2} \right) \frac{\lambda_0}{n_g}$$

where $\lambda_0$ is the wavelength at the design frequency of the filter\. When this condition is satisfied, the contributions from all the resonators add in phase at the resonant frequencies, and the signal is efficiently dropped at the output port\.

Run the script file *Coupled_ring_resonator_filters.msf* to obtain the simulation results. The figure below shows the frequency responses of filters of orders 2 to 5 over two FSRs, calculated with FSR/B = 10 and $L_c=\left(L_r/100\right)_{\lambda/4}$ \(where the subscript denotes the odd multiple of a quarter\-wavelength closest to $L_r/100$\):

![Filters_2to5](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/orders_2_to_5_filters.png)

The periodicity of the frequency response is shown below for a fourth\-order filter \(FSR = 100 GHz, B = 20 GHz\) with $L_c=\left(L_r/100\right)_{\lambda/4}$ and $\left(L_r/200\right)_{\lambda/4}$\. It can be observed that the smaller the value of $L_c$, the larger the usable FSR range becomes:

![Lc_FSR](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Lc_FSR.png)

The influence of the connecting waveguide length on the filter response is illustrated in the figure below\. Using a third\-order filter \(FSR/B = 10\) as an example, the response curves for three values of $L_c$ \($L_r/100$, $L_r/10$, and $L_r/\pi$\) are compared\. It can be observed that as $L_c$ increases, the transmission nulls gradually move toward the dropped band, and the out\-of\-band rejection decreases accordingly \[1\]:

![Lc_Tr_nulls](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Lc_transmission_nulls.png)

Finally, we consider a fourth\-order filter \(FSR/B = 30\) where the total length of the connecting waveguides is set equal to the ring circumference\. The figure below compares the two cases of $L_c=L_r/2$ and $L_c=(L_r/2)_{\lambda/4}$\. The results show that in the latter case, $L_c$ satisfies the odd\-multiple\-of\-a\-quarter\-wavelength condition, but the resulting larger $L_c$ leads to poor rejection\. In the former case, although $L_c$ is smaller, it does not satisfy the odd\-multiple\-of\-a\-quarter\-wavelength condition; as a result, while rejection is improved, the dropped passband is considerably broadened:

![Lc_wavelength](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Lc_a_quarter_wavelength.png)

## Serial\-Coupled Structure

It should be noted that the FSR is inversely proportional to the resonator length, so bending losses may become non\-negligible when the ring length is shortened\. A viable alternative to extend the FSR is to employ the Vernier effect \[3\]\. The basic principle of this effect is to suppress unwanted intermediate resonance peaks in the microrings by adjusting the length ratio of two serial\-coupled resonators, thereby achieving a larger effective FSR\. This approach can be applied to both parallel\-coupled and serial\-coupled structures; a schematic of the latter is shown below:

![Second_order_filter](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/second-order_serial-coupled_ring_filter.png)

Under the Vernier effect, the extended FSR is related to the FSR of each individual resonator by the following relationship \[3\]:

$$FSR_{ex}=m_1FSR_1=m_2FSR_2$$

where $m_1$ and $m_2$ are co\-prime integers, and the subscripts 1 and 2 correspond to the two resonators with ring lengths $L_1$ and $L_2$, respectively\. The length ratio of the two rings is determined by:

$$\frac{m_2}{m_1}=\frac{L_2}{L_1}$$

The extended FSR can also be written as:

$$FSR_{ex}=\frac{(m_2-m_1)FSR_1FSR_2}{FSR_1-FSR_2}$$

In particular, when $m_1-m_2=1$, the above equation yields:

$$FSR_{ex}=\frac{c}{n_{g}(L_1-L_2)}$$

The figure below shows the response of an unoptimized second\-order serial\-coupled filter with $m_1=9$ and $m_2=7$, where the twin\-peak phenomenon and the extended FSR are clearly visible \[3\]:

![Twin-peak_phenomenon](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/twin-peak_phenomenon.png)

If we set $m_2=m_1-1$, the twin peaks can be eliminated\. The figure below shows the optimized response curve, where $m_1=3$ and $m_2=2$ \[3\]:

![Optimized](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/twin-peak_phenomenon_optimized.png)

# References

[1] A\. Melloni, "Synthesis of a parallel\-coupled ring\-resonator filter," Opt\. Lett\. 26, 917 \(2001\)

[2] O\. Schwelb and I\. Frigyes, "A design for a high finesse parallel\-coupled microring resonator filter," Microwave Opt\. Technol\. Lett\. 38, 125 \(2003\)

[3] R\. Boeck, N\. A\. Jaeger, N\. Rouger, and L\. Chrostowski, "Series\-coupled silicon racetrack resonators and the Vernier effect: theory and measurement," Opt\. Express 18, 25151 \(2010\)

