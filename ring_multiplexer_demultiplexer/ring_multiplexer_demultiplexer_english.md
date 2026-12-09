---
title: Ring Multiplexer/Demultiplexer
description: A ring multiplexer/demultiplexer is an optical device based on ring resonators, used in wavelength division multiplexing systems to implement the combining and splitting of multi-wavelength optical signals. When a broadband optical signal propagates along a waveguide, light of a specific wavelength resonates with the ring resonator, is coupled into the ring cavity, and is directed to a designated port, thereby achieving wavelength selection and separation. Conversely, the process is reversible, and optical signals of different wavelengths can also be sequentially merged into the same waveguide and finally combined at the output port into a composite optical signal containing all wavelength components.
language: en-US
businessId: ring-multiplexer-demultiplexer
keywords: Interconnect,Ring Multiplexer/Demultiplexer,Wavelength Division Multiplexing (WDM)
coverImg: https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Ring_demultiplexer.png
updateDate: 2026-11-9 13:12:41
---

# Preface

With the exponential growth in transmission capacity demand driven by fifth-generation mobile communications and data center interconnects, Wavelength Division Multiplexing (WDM) technology has become a core means of improving fiber bandwidth utilization efficiency. In WDM systems, the demultiplexer is responsible for separating optical signals of multiple different wavelengths from a single fiber into their respective channels, and its performance directly determines the crosstalk level and channel isolation of the entire link. Ring resonators, with their advantages of compact structure, excellent wavelength selectivity, and ease of integration, are regarded as ideal building blocks for on-chip WDM demultiplexers. By connecting multiple micro-rings with different resonant wavelengths in a cascaded manner, progressive dropping of multi-channel signals can be achieved, thereby accomplishing channel separation in the frequency domain. Correspondingly, the multiplexer performs the reverse process, combining signals of multiple different wavelengths into a single fiber.

This case constructs 4-channel cascaded ring resonator multiplexing/demultiplexing systems respectively. During simulation, we use an optical network analyzer to characterize the transmission spectra of each drop port (demultiplexing end). The system evaluates the performance of the cascaded structure in terms of channel crosstalk, passband bandwidth, and adjacent channel isolation. By comparing design parameters with different channel spacings and quality factors (Q values), the feasibility of a demultiplexer composed of cascaded ring resonators in a 4-channel scenario is verified.

# Simulation Setup

## Ring Demultiplexer

The structure of the cascaded ring resonator demultiplexer is shown in the figure below, consisting of a four-port optical network analyzer and four cascaded ring resonators. The output center frequency of the optical network analyzer is 193.075 THz, with a sweep range of 2.56 THz. The four ring resonators all have a length of 60 μm and a group refractive index of 4.42. To realize wavelength division multiplexing (WDM) demultiplexing with a 200 GHz channel spacing, the resonant frequencies of the resonators are designed to be 193.1 THz, 193.3 THz, 193.5 THz, and 193.7 THz, corresponding to 4 standard WDM channels.

![Ring_demultiplexer](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Ring_demultiplexer.png)

## Ring Multiplexer

The system structure is shown in the figure below. The system uses four CW Lasers as light sources and four ring resonators as the multiplexer. The parameters of the four ring resonators are consistent with those of the ring demultiplexer. The output frequencies of the light sources are, in order, 193.1 THz, 193.3 THz, 193.5 THz, and 193.7 THz.

![Ring_multiplexer](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/Ring_multiplexer.png)

# Simulation Results

## Ring Demultiplexer

Run the script file *ring\_multiplexer\_demultiplexer\.msf* to plot the transmission spectra of each drop port of each ring resonator (optical network analyzer inputs 1\-4), generating the following figure.

![gain_demultiplexer](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/gain_demultiplexer.png)

The simulation focuses on the performance of the cascaded structure in terms of channel crosstalk, passband bandwidth, and adjacent channel isolation. By comparing design parameters with different channel spacings and quality factors, the feasibility of this scheme in a 4-channel scenario is verified. The definitions of the parameters and the calculation results are given below.

Channel crosstalk is defined as the ratio of the total interference power from all channels within the target drop port to the desired channel signal power, usually expressed in decibels:

$$XT_{m} = 10 \log_{10} \left( \frac{P_{xt}}{P_{signal}} \right)$$

where $P_{xt}$ is the total interference power leaking into the target drop port m, and $P_{signal}$ is the signal power of channel m.

SimWorks Interconnect calculation results:

|$XT_1$|$XT_2$|$XT_3$|$XT_4$|
|---|---|---|---|
|\-195 dB|\-20 dB|\-19 dB|\-18 dB|

Passband bandwidth is defined as the wavelength or frequency width corresponding to the point where the resonant peak power drops to half of the peak power (i.e., −3 dB), and its relationship with the quality factor is:

$$Q = \frac{\lambda_0}{\Delta \lambda_{\text{3dB}}}$$

where $λ_0$ is the resonant center wavelength.

SimWorks Interconnect calculation results:

|$λ_0$|1552\.5 nm|1550\.9 nm|1549\.3 nm|1547\.7 nm|
|---|---|---|---|---|
|$Q$|4827\.5|4832\.5|4837\.5|4842\.5|
|$\Delta \lambda_{\text{3dB}}$|0\.3216 nm|0\.3209 nm|0\.3203 nm|0\.3196 nm|

Adjacent channel isolation is defined as the ratio of the target channel peak power to the leakage power of the adjacent channel, usually expressed in decibels:

$$I_{\text{adj}} = 10 \log_{10} \left( \frac{P_{\text{signal}}}{P_{\text{adjacent}}} \right)$$

where $ P_{\text{signal}}$ is the main signal peak power measured at the target channel's own drop port, and $P_{\text{adjacent}}$ is the leakage power of the adjacent channel measured at the target drop port.

SimWorks Interconnect calculation results:

|Channel/Adjacent Channel|Channel 1/Channel 2|Channel 2/Channel 1|Channel 3/Channel 2|Channel 4/Channel 3|
|---|---|---|---|---|
|$I_{\text{adj}}$|200 dB|20 dB|20 dB|20 dB|

In addition, calculation from the free spectral range (FSR) shows that the FSR of the current design limits its ability to expand to 8 channels. FSR can be expressed as:

$$FSR = \frac{c}{n_g L}$$

where $n_g$ is the group refractive index and $L$ is the ring circumference.

SimWorks Interconnect simulation results:

||RING\_1|RING\_2|RING\_3|RING\_4|
|---|---|---|---|---|
|$FSR$|1\.13 THz|1\.13 THz|1\.13 THz|1\.13 THz|

From the FSR data and the frequency difference between adjacent channels (200 GHz), this demultiplexer can accommodate at most 5 channels. To achieve 8-channel demultiplexing, the FSR would need to reach 1.6 THz.

## Ring Multiplexer

The script continues to run the simulation and plots the results of the optical spectrum analyzer (OSA\_1) as shown below:

![gain_demultiplexer](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/gain_multiplexer.png)

It can be clearly observed from the figure that the four optical channels with center frequencies of 193.1 THz, 193.3 THz, 193.5 THz, and 193.7 THz are all successfully transmitted to the input port of the optical spectrum analyzer (OSA\_1) after passing through the multiplexer, with each channel peak well maintained and no significant attenuation.