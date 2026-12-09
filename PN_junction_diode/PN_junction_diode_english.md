---
title: PN Junction Diode
description: A PN junction diode is a two-terminal device formed by the contact between a p-type semiconductor and an n-type semiconductor. It features unidirectional conductivity, a simple structure, and ease of integration. By applying an external bias, the width of the depletion region and the barrier height can be modulated, enabling functions such as current rectification and switching. Compared with traditional vacuum tubes, PN junction diodes offer advantages such as small size, low power consumption, and fast response. This example uses the finite-difference charge transport (FDCharge) solver to simulate an ideal silicon PN junction diode, obtaining key parameters including the band structure, built-in voltage, depletion region width, current-voltage characteristics, and junction capacitance, and verifying the consistency between the simulation results and the analytical model.
language: en-US
businessId: PN-junction-diode
keywords: FDCharge,PN junction,diode
coverImg: https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/PN_junction_diode_cover.png
updateDate: 2026-09-15 16:30:00
---

# Preface

A PN junction diode is a two-terminal device formed by the contact between a p-type semiconductor and an n-type semiconductor. Its core principle is that the PN junction forms a depletion region and a built-in voltage under thermal equilibrium, thereby exhibiting unidirectional conductivity. When a forward bias is applied, the barrier is lowered and the diffusion current grows exponentially; under reverse bias, the barrier is raised and only a small reverse saturation current exists. Compared with traditional vacuum tubes, PN junction diodes offer advantages such as small size, low power consumption, fast response, and ease of integration, and are widely used in rectification, switching, voltage regulation, photodetection, and other fields. This example uses the finite-difference charge transport (FDCharge) solver to model and simulate an ideal silicon PN junction diode, successfully obtaining key parameters including the band structure, built-in voltage, depletion region width, current-voltage characteristics, and junction capacitance, and verifying the consistency between the simulation results and the analytical model.

![diagram](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/PN_junction_diode_diagram.png)

# Simulation Settings

## Structure Model

The PN junction diode is composed of silicon (Si) and aluminum (Al). Si is the semiconductor substrate of the device and the core medium for all carrier generation, transport, and recombination calculations; Al serves as the electrodes, forming the emitter and the base, respectively. To establish a built-in electric field, the entire Si region is uniformly doped with an N-type dopant (nepi), and a P-type dopant (pwell) is introduced below the emitter to control the carrier transport behavior, as shown in the table below.

| Doping Region | Doping Type | Concentration |
|:---:|:---:|:---:|
| nepi | n | $1 \times 10^{15}\ \text{cm}^{-3}$ |
| pwell | p | $1 \times 10^{17}\ \text{cm}^{-3}$ |

In this example, an ideal PN junction diode is simulated. In the material settings, the semiconductor uses defect-free Si_ideal, neglecting recombination mechanisms such as SRH recombination, Auger recombination, and Radiative recombination. The specific parameters and settings are shown in the figure below.

![Si_ideal](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/PN_junction_diode_Si_ideal.png)

# Simulation Results

## Band Structure

Before extracting the built-in voltage and the depletion region width, the PN junction must be brought into thermal equilibrium. Open the attached *PN_junction_diode.mpps* project and set both the emitter and base voltages to 0 V, i.e., no external bias, as shown in the figure below. At this point, the Fermi level of the device remains flat throughout the structure, and the band bending is entirely caused by the built-in electric field.

![voltage](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/PN_junction_diode_voltage.png)

Run the simulation at zero bias. After the simulation, the band structure of the silicon substrate can be viewed in `FDCharge::Charge Monitor::Bandstructure`, including the conduction band ($E_{\text{c}}$), the valence band ($E_{\text{v}}$), and the intrinsic Fermi level ($E_{\text{i}}$). It can be seen that the band remains flat in the neutral regions of the p-type and n-type regions, while significant band bending occurs in the depletion region. The total height of the band bending corresponds to the built-in voltage ($V_{\text{bi}}$), and the width of the bending region corresponds to the depletion region width ($W$).

![bandstructure_Ei](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/PN_junction_diode_bandstructure_Ei_new.png)

## Built-in Voltage

The built-in voltage $V_{\text{bi}}$ is defined as the difference between two energy levels in the n-type and p-type materials, expressed in eV. The built-in voltage already exists in the absence of an external voltage and does not produce a current. For a PN junction with ideal ohmic contacts, the built-in voltage is independent of the junction distribution. Assuming that the distance between the junction and the contacts is sufficient to establish local thermal equilibrium in the p-type and n-type regions, the built-in voltage $V_{\text{bi}}$ can be determined by:

$$V_{\text{bi}} = \frac{kT}{q} \ln\left(\frac{N_{\text{A}} N_{\text{D}}}{n_{\text{i}}^2}\right)$$

where $k$ is the Boltzmann constant, $T$ is the temperature, $q$ is the elementary charge, $N_{\text{A}}$ is the acceptor concentration in the p-type region, $N_{\text{D}}$ is the donor concentration in the n-type region, and $n_{\text{i}}$ is the intrinsic carrier concentration.

According to the simulation settings, $N_{\text{A}} = 10^{17}\ \text{cm}^{-3}$, $N_{\text{D}} = 10^{15}\ \text{cm}^{-3}$, $n_{\text{i}} = 1.055 \times 10^{10}\ \text{cm}^{-3}$, and $T = 300\ \text{K}$. Substituting these into the above equation and taking $kT/q = 0.025860\ \text{eV}$, the theoretical value of the built-in voltage is approximately $0.7117\ \text{eV}$. Run the *PN_junction_diode_equilibrium.msf* script; it calculates the simulated built-in voltage as $V_{\text{bi}} = 0.711294\ \text{eV}$, which agrees well with the theoretical value.

## Depletion Region Width

When an abrupt junction is formed, the depletion region width $W$ can be predicted using the full depletion approximation:

$$W = \left[\frac{2\varepsilon V_{\text{bi}}}{q} \left(\frac{N_{\text{A}} + N_{\text{D}}}{N_{\text{A}} N_{\text{D}}}\right)\right]^{1/2}$$

where $\varepsilon$ is the permittivity of the material. This expression is based on the following assumptions:

- The dopants are fully ionized;
- The junction is an abrupt junction;
- The carrier concentration in the space charge region is neglected ($N_{\text{A}} \gg p$ and $N_{\text{D}} \gg n$).

In this example, $N_{\text{A}} \gg N_{\text{D}}$, and the space charge layer is mainly distributed on the more lightly doped side, so the above expression can be simplified to:

$$W \approx W_{\text{n}} = \left[ \frac{2\varepsilon V_{\text{bi}}}{q} \left( \frac{1}{N_{\text{D}}} \right) \right]^{1/2}$$

In the simulation, $N_{\text{A}} = 10^{17}\ \text{cm}^{-3}$, $N_{\text{D}} = 10^{15}\ \text{cm}^{-3}$, $V_{\text{bi}} = 0.712\ \text{eV}$, and $\varepsilon_{\text{r}} = 11.7$. Substituting these into the above equation gives $W = 0.96\ \text{μm}$. The *PN_junction_diode_equilibrium.msf* script extracts and plots the conduction band energy, as shown in the figure, and also calculates the simulated depletion region width as $W = 1.1\ \text{μm}$. The difference between the theoretical and simulated values arises because the full depletion approximation is not sufficiently accurate: electrons and holes still exist within the space charge layer, and their concentrations are quite significant near the edges of this region, compensating the ionized dopant charges and thereby broadening the space charge layer.

![depletion_width](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/PN_junction_diode_depletion_width.png)

## Current-Voltage Characteristics

Assuming that recombination in the space charge region can be neglected, the diode equation can be derived based on the description of carrier injection current through the PN junction:

$$I = qA \left[ \frac{D_{\text{p}}}{L_{\text{p}}} p_{\text{n}} + \frac{D_{\text{n}}}{L_{\text{n}}} n_{\text{p}} \right] (e^{qV/(kT)} - 1) = I_{\text{0}} (e^{qV/(kT)} - 1)$$

where $A$ is the junction area, $V$ is the applied voltage, $D_{\text{n,p}}$ are the diffusion coefficients, $L_{\text{n,p}}$ are the diffusion lengths, and $I_{\text{0}}$ is the reverse saturation current, expressed in terms of the minority carrier hole concentration $p_{\text{n}}$ in the n-type region and the minority carrier electron concentration $n_{\text{p}}$ in the p-type region.

Run the *PN_junction_diode_iv.msf* script to obtain the forward current-voltage characteristics of the diode. The script sets the emitter bias from 0.05 ~ 0.5 V, automatically runs the simulation to extract and plot the emitter current $I$, and sets the y-axis scale to logarithmic, with the results shown below.

![IV](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/PN_junction_diode_IV.png)

When the emitter bias is positive, the diode is forward-biased and the current grows exponentially with the bias:

$$I = I_{\text{0}} \left( e^{qV/\eta kT} - 1 \right) \approx I_0 e^{qV/\eta kT}$$

where $\eta$ is the ideality factor. Taking the logarithm of the above equation shows that in logarithmic coordinates $\log_{10}(I) \propto V$, i.e., the slope of the curve should be constant, which is consistent with the theoretical result.

## Junction Capacitance

Due to the charge accumulation at the depletion layer, the PN junction has a capacitance, defined as:

$$C = \frac{dQ}{dV_{\text{R}}} \quad [\text{F/cm}]$$

For an ideal PN junction, the capacitance can be calculated by:

$$C = \sqrt{\frac{q\varepsilon_{\text{s}} N_{\text{A}} N_{\text{D}}}{2(V_{\text{bi}} + V_{\text{R}})(N_{\text{A}} + N_{\text{D}})}}$$

When $N_{\text{A}} \gg N_{\text{D}}$, this expression can be simplified to:

$$C = \sqrt{\frac{q\varepsilon_{\text{s}} N_{\text{D}}}{2(V_{\text{bi}} + V_{\text{R}})}}$$

Run the *PN_junction_diode_capacitance.msf* script, which sets the emitter bias from -0.2 ~ -4 V, automatically runs the simulation, and calculates the variation of the junction capacitance with the bias voltage. In addition, the theoretical capacitance $C_{\text{j}}$ is calculated based on the above simplified expression, as shown in the figure. It can be seen that the simulation results $C_{\text{n}}$ and $C_{\text{p}}$ essentially coincide, and the theoretical value $C_{\text{j}}$ and the simulation curves all decrease with increasing reverse bias, showing the same trend. The theoretical capacitance is slightly lower than the simulation results because the above formula is based on the full depletion approximation, i.e., it assumes that the carriers in the depletion region are completely depleted and that the carrier concentration at the edge of the depletion region changes abruptly. In the actual simulation, however, there is a transition distribution of carrier concentration at the edge of the depletion region, and the contribution of the p-type side to the space charge layer is not strictly zero.

![capacitance](https://simworksofficial-files.oss-cn-beijing.aliyuncs.com/mdfile/resources/img/PN_junction_diode_capacitance_new.png)