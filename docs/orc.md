# Organic Rankine Cycles (ORCs)
## Background
ORCs are broadly considered to be the most mature and technologically viable option for the conversion of low-grade waste-heat into electricity [@ebrahimiReviewDataCenter2014]. ORCs can exhibit 2nd law efficiencies of 50% at DC temperatures and have seen widespread use in other sectors since their introduction.

% flesh this section out
% could cover some of the existing work

## Theory
A simple & ideal ORC consists of:
1. The liquid working fluid is pumped to the evaporator (Isentropic compression).  
2. A heat source then boils the working fluid at constant pressure (Isobaric heat addition).  
3. Energy is extracted as the gas passes through an expansion device (Isentropic expansion).  
4. The gas is passed through a condenser. Heat is rejected to the environment (Isobaric heat rejection) and the cycle repeats.

```{figure} img/orc_ts_diagrams.png
:name: fig-orc-ts-diagrams
:align: center

T-S diagrams for ORCs operating with Wet (left), Isentropic (middle) and Dry (right) fluids. Reproduced from [@ebrahimiViabilityUltraLow2017].
```

The choice of working fluid is crucial to optimising ORC performance and there are a number of constraints on the cycle operating conditions.   

The energy supplied by the data centre is given by:  
```{math}
\dot{Q}_{evap} = \dot{m} (h_{3}-h_2)
```

The pump work is given by:  
```{math}
\dot{W}_p = \dot{m} (h_2 - h_1)
```

The turbine output is given by:  
```{math}
\dot{W}_t = \dot{m} (h_3 - h_4)
```

The cycle efficiency is given by:  
```{math}
\eta = \frac{\dot{W}_{t}- \dot{W}_p}{ \dot{Q}_{evap}}
```

Expressing this in terms of the enthalpy of the working fluid:

```{math}
\eta = \frac{(h_3-h_4)- (h_{2}-h_1)}{h_3-h_2}
```

We can now analyse the degrees of freedom and constraints on each parameter. For a given system, the isentropic efficiencies and pressure drops in the heat exchanger must be known.   

```{math}
s_4 = s_3 / \eta_{turb}
```
```{math}
s_2 = s_1 / \eta_{pump}
```
```{math}
p_3 = p_2 - dp_{evap}
```
```{math}
p_1 = p_4 - dp_{cond}
```

The working fluid must remain a liquid within the pump and cannot be cooled further than the temperature of heat rejection. This sets the lower limit of the condenser pressure to the saturation pressure at this temperature.

The fluid must remain a gas as it passes through the turbine to avoid damage to the turbine. In addition, the turbine inlet cannot be hotter than the temperature of the heat source. This sets an upper limit on the turbine inlet pressure, at the pressure of the saturated vapour at this temperature. A second, upper limit is placed on wet fluids due to the gradient of the saturation curve and sets the minimum degree of superheat. Ebrahimi et. Al found that superheat lowers the efficiency of ORCs under DC operating conditions [@ebrahimiViabilityUltraLow2017]. This is because the superheat lowers the average temperature of heat addition for a given heat supply, resulting in a loss of exergy. Dry and Isentropic fluids are favoured for this reason. A lower limit is placed on the turbine inlet pressure by the requirement for the turbine output to be greater than the pump work (>0 efficiency).

Given these conditions, a model is formed that makes as few assumptions as possible (minimising the input parameters) to calculate the most efficient ORC with this plant layout. This can be expanded to include variants with internal heat recovery. The parameters are shown in the table below. 

Each parameter reduces the degrees of freedom of the system, until there is only one possible thermodynamic cycle that fulfills the conditions. The pressure ratio, and condenser pressure need to be set for each fluid to maximise the efficiency of the cycle. The effect of modifying component parameters, such as the effectiveness of heat transfer within the heat exchangers or pump flow curves can be added to increase the accuracy, but current literature tends to neglect the specifics of implementation as the focus is on feasibility and rapid decision making for the far more influential parts of the system, such as working fluid.
% I need citations throughout in this section

```{list-table} Table 4: Constraints of the Organic Rankine Cycle
:header-rows: 1
:name: table-orc-constraints

* - Cycle State
  - Parameters and Constraints Required
* - 1 (Condenser outlet)
  - $T > T_{Amb}$ ⇒ P > Pressure of Saturated liquid at $T_{amb}$. $p_1 = p_4 - dp_{cond}$
* - 2 (Pump outlet)
  - $s_2 = s_1 / \eta_{pump}$
* - 3 (Evaporator outlet)
  - $T < T_{H}$ ⇒ P < Pressure of Saturated Vapour at $T_H$. If fluid is wet, P < Minimum pressure required to ensure that the fluid is a saturated vapour at the condenser inlet. P > Pressure required to ensure that turbine work exceeds pump work. $p_3 = p_2 - dp_{evap}$
* - 4 (Turbine outlet)
  - $s_4 = s_3 / \eta_{turb}$
```

# Development of an open-source model for ORCs.
The ORC system was modelled in TESPy, an open-source, thermal engineering library for Python. The accuracy of the model was verified against the results from [@magoPerformanceAnalysisDifferent2007]. The details of the modelling can be found in [[04.1.1-orc-model.ipynb]]

# Optimising ORCs
## cover previous work optimising ORCs