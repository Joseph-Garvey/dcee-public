% Cover existing literature

# Developments in DC Energy Efficiency
The turn of the 2010s saw a significant improvement in DC energy efficiency. Traditional facilities forced chilled air through heatsinks attached to IT equipment. Air is an inefficient medium for thermal transfer, requiring large temperature deltas between IT equipment and refrigeration equipment to compensate. This resulted in high PUE values and as much as 40% of the facility energy being consumed by cooling apparatus, rather than the IT equipment. Operators were motivated to adopt more-efficient cooling designs both to lower OPEX and to cope with the end of Dennard scaling, which had previously allowed processor manufacturers to increase clock frequencies (thus improving performance) with each generation without significantly increasing power consumption. 
%**ADD DENARD CITATIONS AND MORE IN DEPTH READING HERE**%
From 2007 to 2014, the adoption of easy and cost-effective measures resulted in PUE plumetting from 2.5 to 1.65. Since then, average PUEs have seen little improvement.

However, these Industry-wide averages obscure the changes of the last decade. Despite obvious cost benefits to newer facilities, it has proven cost-prohibitive for legacy facilities (which make up enarly half of all currently operating facilities) to adopt technologies such as liquid cooling. Recent facilities have achieved PUEs of 1.3, whilst the best can achieve as low as 1.14 [@donnellanUptimeInstituteGlobal2024].
 
```{figure} img/pue_trend.png
:name: fig-pue-trend
:align: center

Average PUE from 2007 to 2024. Source: Uptime Institute Global Data Center Survey 2024 [@donnellanUptimeInstituteGlobal2024].
```

%THE LARGE INCREASE IN GPU POWER DENSITY = FORCED TO!
%THIS IS WHAT HAS ENABLED HEAT RECOVERY TO BECOME VIABLE!
%IN ADDITION TO LOWER DT

%**TODO thermal flux increaess**

# Energy & Exergy Flows within Datacentres
All electrical energy that enters the DC facility must eventually be transformed into heat. The majority of facility exergy loss occurs due to the irreversible conversion of electricity into heat. By analysing the energy flows and temperatures within the facility, efforts to improve DC efficiency can be targeted towards the most impactful changes.

Energy flows and temperature vary, depending on the specific hardware used, the facility configuration and use-case of the IT equipment. We can broadly categorise DCs into HPC/AI and "traditional" facilities. Traditional facilities are likely to be older, with lower rack density, and more power spent on cooling equipment, networking and storage.

```{table} Table 1: IT energy split by application [@coriglianoTurningDataCenter2024]
|  | HPC | Standard |  |
| :---- | :---: | :---: | :---: |
| Component | % of Heat | % of Heat | Temperature (C) |
| Processor | 63% | 30% | 85 |
| DC-DC Conversion | 13% | 10% | 50 |
| IO Processor | 10% | 3% | 40 |
| Memory | 14% | 11% | 70 |
| AC/DC Conversion |  | 25% | 55 |
| Fans |  | 9% | 40 |
| Disk Drives |  | 6% | 45 |
| Motherboard |  | 3% | 40 |
| Other |  | 3% |  |
```

Cooling and heat recovery is constrained by the need for ambient conditions to fall into ASHRAE guidelines (**cite**), intended to preserve the IT equipment and provide a comfortable environment for human operators. Whilst the concentration of DC energy into dense processors that can tolerate much higher temperatures may seem ideal for reducing exergy destruction, the desire for higher memory speeds has pushed manufacturers to integrate memory packages into the processor die. As a result, the processor must run at a lower temperature to ensure adequate memory stability. **cite this stuff**

%**have I separated the background and my own theory well enough here or do I need to break out the og stuff i wrote about PUE into a separate thing?**

%# System Model?

%# What are we doing with the processor... what's the goal?
%The goal of an efficient AI/HPC data centre is to provide as much computation as possible, with the least cost. The onging energy consumption is a significant factor in cost. Hence we model efficiency....