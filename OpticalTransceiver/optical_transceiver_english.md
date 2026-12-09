---
title: Optical Transceiver
description: An optical transceiver is a packaged device that integrates both transmit and receive functions. It is an important component of optical network equipment and is responsible for converting between electrical and optical signals. This case builds an optical transceiver link consisting of an externally modulated NRZ transmitter and a PIN direct-detection receiver, and analyzes the evolution of the signal from the transmitter to the receiver through time-domain simulation. The case focuses on how to determine the time-domain simulation parameters (time window, sampling rate, and number of sampling points), and uses an eye diagram analyzer to examine the impact of channel attenuation on the received eye diagram, that is, as attenuation increases, the received signal power decreases, the effect of thermal noise becomes relatively stronger, and the eye diagram gradually closes. This provides a simulation reference for the design of optical transceiver links and the evaluation of signal integrity.
language: en-US
businessId: optical-transceiver
keywords: Interconnect,Optical Transceiver
coverImg: https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/optical_transceiver_schematic_diagram.png
updateDate: 2026-11-12 16:04:11
---

# Preface

An optical transceiver is a packaged device that integrates both transmit and receive functions. It is an important component of optical network equipment and is responsible for converting between electrical and optical signals. The circuit in this case consists of an externally modulated NRZ transmitter and a receiver based on a PIN photodiode, and the evolution of the signal from the transmitter to the receiver is analyzed through time-domain simulation. The case focuses on how to determine the time-domain simulation parameters (time window, sampling rate, and number of sampling points), and uses an eye diagram analyzer to examine the impact of channel attenuation on the received eye diagram: as attenuation increases, the received signal power decreases, the effect of thermal noise becomes relatively stronger, and the eye diagram gradually closes. This case can provide a simulation reference for the design of optical transceiver links and the evaluation of signal integrity.

# Simulation Settings

The dataflow simulator in SimWorks Interconnect supports time-domain simulation, in which each data item is a signal sample with a timestamp, so time-domain impairments such as intersymbol interference can be simulated. The circuit in this case consists of an externally modulated NRZ transmitter and a receiver based on a PIN photodiode. During construction, the corresponding components are called from the component library, connected, and their properties are set to build the transmitter and receiver modules separately. Then analyzers such as an oscilloscope, a spectrum analyzer, and an eye diagram analyzer are inserted into the link to perform signal integrity analysis on the transmitted and received waveforms. The complete optical transceiver link is shown in the figure below:

![transceiver.png](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/optical_transceiver_schematic_diagram.png)

Time-domain simulation requires setting the time window and the number of sampling points, which together determine the simulation sampling rate. To simplify parameter estimation, the bit rate, number of samples per bit, and bit sequence length at the transmitter can be defined directly, and SimWorks Interconnect automatically calculates the time window, sampling rate, and number of sampling points. Let the sequence length be $L_B$, the bit period be $T_B$, the bit rate be $B_R$, and the number of samples per bit be $N_{S/B}$. Then:

The simulation time window is:

$$t_w = L_B·T_B = \frac{L_B}{B_R}$$

The simulation sampling rate is:

$$f_S = \frac{N_{S/B}}{T_B} = N_{S/B}B_R$$

The number of sampling points is:

$$N_S = L_B·N_{S/B} = t_wf_S$$

For analog signals, the simulation time window can be defined directly as:

$$t_w = N_ST_S = \frac{N_S}{f_S}$$

where $T_S$ is the sampling period. For example, in this case the bit rate $B_R$ is 2.5 Gbit/s, the sequence length $L_B$ is 256 bit, and the number of samples per bit $N_{S/B}$ is 64. The calculation gives a number of sampling points $N_S$ of 16384, a simulation time window $t_w$ of 102.4 ns, and a simulation sampling rate $f_S$ of 160 GHz. Depending on the simulation input properties, the above parameters can be calculated automatically by SimWorks Interconnect.

# Simulation Results

The eye diagram analyzer extracts the signal from the output port of the Bessel filter and generates an eye diagram for signal integrity analysis. Because there is a transmission delay between the transmitter output and the receiver input, the eye diagram analyzer uses the original signal of the NRZ pulse generator as a reference to estimate and compensate for this delay, thereby achieving sampling-time alignment. Channel attenuation is simulated by an attenuator component. Run the script file *transceiver.msf* to run the simulation and obtain the eye diagrams under different attenuation values:

![eye_diagrams.png](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/eye_diagrams_under_different_attenuation.png)

It can be seen that as attenuation increases, the effect of thermal noise at the receiver becomes stronger, the eye diagram gradually closes, and the signal quality deteriorates significantly.

The analyzer can be inserted at different nodes of the circuit to analyze in detail the evolution of the signal from the transmitter to the receiver. For example, the time-domain waveforms are observed at the transmitter output, after the channel, at the receiver input, and at the filter output, respectively, to locate the main source of signal degradation.

![signal.png](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/signal_from_transmitter_to_receiver.png)

It can be seen that the waveform at the transmitter output has the largest amplitude, clear high and low levels, and steep edges, indicating that the signal quality at the transmitter is good. After passing through the channel, the attenuator reduces the signal power, and the waveform amplitude decreases significantly, but the high and low levels are still distinguishable and the waveform shape has not yet been significantly distorted. When it reaches the receiver input, the signal is further weakened, while the receiver thermal noise remains essentially unchanged, so the signal-to-noise ratio decreases, the relative fluctuation of noise on the waveform increases, the distinguishability of high and low levels decreases, and the signal quality deteriorates significantly. Finally, after filtering by the filter, the out-of-band noise is suppressed, the signal-to-noise ratio recovers somewhat, and the waveform quality is improved. It can thus be seen that the main source of signal degradation in this link is the decrease in received power caused by channel attenuation and the relatively stronger effect of thermal noise, rather than the output quality of the transmitter itself. The filter can restore signal quality to some extent.

# References

[1] J. Senior, "Optical Fiber Communications: Principles and Practice," 3rd ed., Pearson Education Limited (2009)