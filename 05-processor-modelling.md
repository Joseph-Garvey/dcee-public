# Modelling DC Processors
# Processor Power Consumption
:::{tip} Dynamic Power
The power input to a processor can be divided into *dynamic power*,  which is consumed in the process of switching logic states (computation) and *static power*, a product of leakage currents in the processor. *Dynamic power* is a function of the load capacitance *C*, the voltage swing V and clock speed  *f.* Modern processors contain many logic components Nc , over which individual contributions are summed. The larger the computational load, the larger the dynamic power consumption will be.

```{math}
P_{\text{dynamic}} = \sum_{n=1}^{N_c} C_n V_n^2 f_n
```
:::

:::{tip} Static Power
*Static power* is consumed regardless of computational load. A detailed explanation of the mechanisms behind leakage current can be found in [@liaoTemperatureSupplyVoltage2005] and [@priceOptimizingPerformanceWatt2016]. *Subthreshold leakage* dominates the process nodes currently available; The effect of other mechanisms may be neglected. According to [@priceOptimizingPerformanceWatt2016], the subthreshold leakage current of a MOS device can be expressed as:

```{math}
I_{\text{sub}} = A_s \frac{W}{L} \left(\frac{kT}{q}\right)^2 e^{\frac{q(V_{\text{gs}} - V_{\text{thr}})}{nkT}}
```

where "As is a technology-dependent constant, W and L  are device's effective channel width and length, Vgs is gate-to-source voltage, and n is the transistor's subthreshold swing coefficient. The quantity kT/q is the thermal voltage, where k is Boltzmann's constant, q is electron charge, and T is temperature. The threshold voltage Vthr is also a (non-linear) function of temperature, decreasing with increasing temperature." By the definition of subthreshold, ( VGS - Vthr ) <0. q/k is a universal constant 11606K/V and n ≈ 1. Static power thus  increases monotonically, and non-linearly with increasing temperature according to:

```{math}
P_{static} \propto I_{sub} \propto T^2 e^{-b/T} \therefore P_{static} = aT^2 e^{-b/T}
```

```{math}
P_{total} = P_{dynamic} + P_{static}
```

where a,b, c (>0) are constants that describe the characteristics of the processor.
:::

## Processor Control & Operating Limits
The operating conditions of a processor are bound by the limits on voltage, frequency, maximum temperature and total power. Beyond the maximum temperature, chip reliability is not guaranteed [@ebrahimiReviewDataCenter2014]. DVFS (Dynamic Voltage and Frequency Scaling) is a control system that is used to ensure maximum efficiency of operation within these constraints. For example, different workloads will require the use of different elements of the processor (memory, retrieval from storage, processing etc.) will consume different amounts of power at the same frequency. DVFS will maximise the clock frequency that keeps the processor within TDP (Thermal Design Power) limits. The frequency and voltage settings are determined by the manufacturer to ensure stable operation within the operating window. Therefore, if the processor is operating below its TDP or temperature limit, the power consumption will increase until either limit is reached. Correct tuning of DVFS can increase efficiency by up to 48% [@priceOptimizingPerformanceWatt2016].

Considering the balance of plant between the GPU and cooling apparatus, if the cooling power exceeds the GPU's current power consumption, the GPU temperature will decrease until it reaches thermal equilibrium. However, if the cooling power is less than the GPU's output power, the GPU temperature will increase until the temperature limit is reached. DVFS will reduce GPU power in a process known as "thermal throttling" to ensure that the temperature limit is not exceeded. Temperature-aware DVFS adds the modelling of dynamic and static power, optimising the temperature of the GPU to the cooling conditions to maximise performance and efficiency.

The model presented in here is an oversimplification due to the interrelationship between the stable frequency and voltage, acceptable voltage range, temperature and DVFS. In addition, modern processors also feature "hierarchical memory, different clock domains".

## Background Notes
Price et Al. are the only researchers (to the author's knowledge) to investigate the temperature dependence of GPU efficiency under DVFS control systems and publish publicly available results [@priceOptimizingPerformanceWatt2016]. Their study focussed on an NVIDIA "Kepler" K20 GPU, which was popular in HPC applications at the time. Whilst they acknowledged that the model was an oversimplification, their measurements indicate that temperature dependence is independent of frequency and voltage effects. Hence, for a given workload at factory DCFS settings, the "Dynamic + Static" model is sufficient for modelling GPU power consumption.

GPU manufacturers such as AMD, NVIDIA and Intel likely perform these tests internally to set the parameters of their DVFS models and were contacted for comment, but did not provide data. Despite the significance of these results for HPC temperature optimization, there have been no other attempts that the author is aware of to perform and validate measurements on newer GPUs and CPUs. However, given that the underlying physics and control systems used by DVFS have not changed in the time since, it can be assumed that the model is equally valid for describing modern processors. Furthermore, the Kepler architecture is the ancestor of modern AI and HPC GPUs and despite advances in technology since, does not differ significantly in its operation [@NVIDIAH100Product].

```{list-table} Table 2: Operating limits of the NVIDIA H100 GPU [@NVIDIAH100Product]
:header-rows: 1
:name: table-h100-specs

* - Specification
  - Applies to
  - Thermal Parameter Value
* - Thermal qualification temperature
  - GPU
  - $T_{AVG} = 87°C$
* - 
  - HBM
  - $T_{HBM} = 95°C$
* - Maximum operating temperature
  - GPU
  - $T_{LIMIT} = 90°C$
* - Hardware slowdown temperature (50% clock slowdown)
  - GPU
  - $T_{LIMIT} = 92°C$
* - Hardware shutdown temperature
  - GPU
  - $T_{LIMIT} = 95°C$
```

## Analysis of Price et. Al's results
```{figure} img/K20_power_efficiency_vs_temp.png
:name: fig-k20-efficiency
:align: center

Power Consumption and Computational Efficiency versus Temperature for an NVIDIA K20 GPU at 3 different clock settings using the model described [@priceOptimizingPerformanceWatt2016].
```

Efficiency at stock settings for the NVIDIA K20 drops by nearly 10% from 30℃ to 90℃. The carnot efficiency at this temperature with 20℃ ambient conditions is only 20%. Thus, the change in processing efficiency from changing the coolant temperature necessitates an exergetic efficiency approaching 50% at 90℃ for the tradeoff to be worth it. This highlights the importance of including the processor thermal characteristics within the heat recovery model, yet despite its significance, all known existing models fail to account for the effect of leakage currents within the processors.

The model presented here is validated within HPC applications by the results from IBM's Aquasar system, in which the power consumption of electronics increased by 7±1% as the coolant temperature rose from 30℃ to 60℃. This is twice the drop in efficiency observed in Price et. Al. They attribute this loss to leakage currents and increases in electrical resistance [@zimmermannAquasarHotWater2012].

## Conclusions

Previous metrics for DC efficiency focussed on optimizing PUE, rather than performance per watt. Performance per watt is the more desirable metric for HPC systems. Processors exhibit a temperature-dependent efficiency which can be modelled as a decreasing monotonic function. The loss in efficiency with temperature is significant, as it is of the same order of magnitude as the Carnot efficiency. In the absence of additional data, the coefficients in Price et. Al. are used as a baseline estimate of the losses. Coefficients for a given workload and GPU can be measured by fixing the workload, clock and voltage settings of the GPU and varying the temperature setpoint. In real DCs, these losses are likely to be higher, as shown by the results from Aquasar.

# Heat Transfer from the Processor
As highlighted in (**NOTE SECTION**), heat transfer from the processor is incredibly important for heat recovery and minimising exergy loss. Further details of the exergetic losses within processors can be found within Shah et. Al, upon which the majority of this discussion is based [@shahExergyBasedFigureofMeritElectronic2005].

Processors are placed onto a PCB and covered by a "lid", which protects the fragile silicon die from damage. In a traditional air-cooled processor, a heatsink is placed on top of the lid {fig-cpu-cross-section}. Air is forced through the heatsink, which has a large surface area to promote heat transfer to the air. The vast majority of the heat is transferred through the heatsink, but a small portion will leak through the PCB {fig-heat-transfer-paths}.

```{figure} img/cpu_cross_section.png
:name: fig-cpu-cross-section
:align: center

Diagram of a CPU cross-section. Reproduced from [@shahExergyBasedFigureofMeritElectronic2005].
```

```{figure} img/heat_transfer_paths.png
:name: fig-heat-transfer-paths
:align: center

Heat transfer paths and resistances within processors. Reproduced from [@shahExergyBasedFigureofMeritElectronic2005].
```

No element of the processor is perfectly flat {fig-cpu-geometry}, nor perfectly aligned. Thermal Interface Materials (TIMs) are used to correct for these imperfections, preventing pockets of air from creating local hotspots of poor heat transfer. GPUs, which are typically fitted with heatsinks from the factory, omit the processor lid as the increase in safety is not deemed to be worth the reduction in heat transfer. Heat is not produced evenly across the processor surface, as the die is much smaller than the IHS and is itself split into areas of low power memory and high power compute. Thermal performance can be increased through the use of working fluids with greater heat capacities, high conductivity thermal interface materials and optimising the heatsink to the spatial heterogeneity of the processor.

```{figure} img/cpu-geometry.png
:name: fig-cpu-geometry
:align: center

Cross sectional view of CPU geometry. Reproduced from [@wangHeatTransferPressure2025].
```

```{figure} img/gpu-surface-profile.png
:name: fig-gpu-surface-profile
:align: center

Measured surface profile of an NVIDIA GV100 GPU die. Reproduced from [@yukselThermalMechanicalDesign2019].
```

A recent innovation is the use of "liquid metal" thermal interface materials, such as galinstan eutectic alloys [@ThermalGrizzlyConductonaut]. Liquid metal TIMs are electrically conductive and sometimes corrosive to other metals [@lourencoThermalConductivityNearEutectic2024]. Extreme care must be taken to contain them to the surface of the processor die, a task made more difficult by the low viscosity compared to pastes. Nonetheless, the thermal benefits have been significant enough for OEMs to justify the risk and difficulty of application in both professional and consumer products. ASUS claims that their use of liquid metal TIMs has reduced processor temperatures by 10-20℃ [@OurPatentedProcess].

```{figure} img/tim_interface.png
:name: fig-tim-interface
:align: center

Diagram of the CPU-Cooler interface. TIMs ensure effective thermal transfer by filling the gap between surfaces. Reproduced from [@ThermalGrizzlyConductonaut].
```

Within the die-lid interface, the compounding factors of the largest temperatures and largest thermal resistance result in up to 90% of the exergy loss within the processor occurring between the processor die and lid. Opting for a galistan TIM (25-30 W/mK) compared to a traditional thermal grease (3 W/mK) can substantially reduce this loss. 

The loss in the thermal interface materials is given by:

```{math}
R = \frac{t}{kA}
```

For the processor examined in Shah et. Al, R=113.6mK/W. Delidding the processor (removing the IHS and TIM2)  reduces the temperature drop to the heatsink by 16% (R=95.5mK/W). Replacing TIM1 with a galistan eutectic (k=27) reduces this by a further 80% (R=18.32mK/W) [@lourencoThermalConductivityNearEutectic2024]. Here, we neglect the temperature dependency of galistan's thermal resistance. At 100W without intervention there is an 11.36℃ temperature drop between the die and heatsink. With delidding and galistan, this drops to 1.8℃. Whilst the relative effect will vary for other applications due to die area, power density and substrate conductivity, if the same chip produced the 300W of modern HPC CPUs, the improvement would be 28℃. These results align with ASUS' claimed figures.

### Water Cooling & Coldplates

Direct Liquid Cooling (DLC) has become a popular method of increasing the effectiveness of processor heat transfer. A "coldplate" is a fluid heat-exchanger mounted to the processor, and may cover other high-power components such as memory chips and voltage regulators (VRMs). A large fin density is used to maximise the heat transfer density and allow for much closer packing of processing components. Data from miscellaneous coldplates has been collected and is illustrated below:

```{figure} img/waterblocks.png
:name: fig-coldplate-performance
:align: center

Pressure Drops and Effectiveness of Heat Transfer vs. Flow Rate for a wide sample of coldplates. Compiled from [@yukselThermalMechanicalDesign2019; @CominoMotherboardAMD; @CominoWaterblockNVIDIA; @CominoWaterblockNVIDIAa; @CominoCPU3rd; @OMNIAllMetalColdplates].
```

The pressure drop in cold plates is significant and much greater than the square-law relationship would suggest, due to changes in the turbulent flow between fins and within the tight bends imposed on the flow path. The data from Comino's AMD server blocks highlights the importance of optimising the cold plate to the CPU package design. An identical cold plate can exhibit significantly differing thermal-flow characteristics depending on the CPU used. For example, the thermal conductivity with the EPYC 7252 exceeds that of the Threadripper below 1LPM, whilst the two Threadripper models, the 3975WX 32 core and 3995WX 64 core, exhibit thermal characteristics differing by a factor of two, despite sharing a die design. Industry-leading coldplates such as those used in the Cambridge DAWN supercomputer show thermal conductivities surpassing 0.02℃/W. For a 700W AI GPU like the NVIDIA H100, this drops the temperature delta down to 14℃ at modest flow rates, whilst for a 200W HPC CPU, the temperature delta between CPU and coolant is just 4℃, compared to the 30℃ drop from the worst competitor at the same flow rate.

```{list-table} Table 3: Typical Hot Water Cooled DC Temperature Values [@ebrahimiReviewDataCenter2014]
:header-rows: 1
:name: table-hot-water-cooling

* - Hot Water Cooling
  - Min Temperature ℃
  - Max Temperature ℃
* - Water supply to server
  - 60
  - 75
* - Water rise from server
  - 2
  - 5
* - Flow rate per rack
  - 840
  - 1680
* - ΔT from water to processor lid/IHS
  - 5
  - 18
* - CDU flow rate
  - 840
  - 1680
* - CDU supply temperature above ambient
  - 3
  - 5
```

### Immersion Cooling

Immersion cooling is a method of heat removal in which IT equipment can be submerged in a dielectric fluid, which either remains a liquid or boils in the process of heat transfer. Both are able to capture a much greater % of the heat from IT equipment and at higher temperatures, as heat from non-processing components, which can be as high as 70℃ (Table 1) is removed without the need for rack door heat exchangers. Microchannel heat sinks are used to increase the surface area between the processors and fluid. Two-phase solutions take advantage of the much higher heat flux from nucleate boiling and are hugely beneficial for heat recovery. The temperature difference between the fluid and the CPU can be minimised as the enthalpy of vaporization results in constant temperature heat transfer with the CPU. Likewise, transfer to heat recovery methods can be optimised by allowing the fluid to cool within the two-phase region. The more heat is added to the recovery cycle at as close to the CPU temperature as possible, the greater the recovery efficiency. Figure 13 showcases the effects of modifying the ratio of heat capacities either side of an idealised heat exchanger. For fluids within the two-phase region, heat transfer occurs isothermally until  the fluid saturates and becomes a superheated gas or subcooled fluid {fig-boiling-condensing}.

```{figure} img/hx-vary-capacity.png
:name: fig-heat-transfer-fluids
:align: center

Idealised heat transfer between fluids in which the ratio of fluid heat capacities varies.
```

```{figure} img/hx-2-phase.png
:name: fig-boiling-condensing
:align: center

Simplified representation of boiling and condensing fluid heat transfer. The hot fluid has a saturation temperature of 60℃, whilst the cold fluid saturates at 40℃.
```