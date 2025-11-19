---
title: 1. Introduction
---

# Motivation & Emissions?
% can probably simplify this down and move some of the detailed stuff on air cooling later to a "how did we get here?" - KISS
When leading experts established the UK's priorities for an "Absolute Zero" emissions future in 2019, computing was a negligible part of the country's emissions and energy consumption, ranking far below activities such as transportation, construction and food production [@allwoodAbsoluteZero2019]. Computing is easily decarbonised by renewable energy. As a result, research efforts were directed towards activities which could not be electrified (the production of concrete), or consumed vast quantities of energy, such as heating.

As internet speeds grew through the 2000s, it became possible to centralise IT infrastrcture and create what became known as "the cloud". IT systems were no longer distributed between consumers, but centralised systems. High-speed interconnects between different compute nodes enabled tasks that were once prohibitively slow to be parallelised. Whilst CPUs were limited to single-digit core counts, NVIDIA's introduction of CUDA in 2007 enabled parallel compute across thousands of GPU cores. This led to the emergence of "High Performance Computing" (HPC).

Demand for "cloud compute" surged as simulations and machine learning models that couldn't have existed became possible. DCs switched from providing networking and storage solutions to providing large-scale compute. HPC servers have significantly higher power density than traditional networking or storage units. Rack density increased substantially and managing the heat produced by IT equipment became a challenge for DC operators.
%rack density citation should be moved later, remember the point is to tell the story here and delve into the background later in depth%

However, the switch to HPC was not the only contributor to operators' thermal challenges. For a long time, increases in IT power were offset by the rapid doubling of transistor density, affordability and efficiency (together known as Moore's and Koomey's laws) and investments in more efficient cooling systems (See fig 19) [@goldmansachsAIPoisedDrive24].

Until recently, DC faciltiies were cooled by a closed cycling of air between "hot" and "cold" server aisles. The cycle was maintained within a strict operating window, defined by ASHRAE guidlines [@thermal-guidelines-data] to prevent damage to sensitive components. The low heat capacity of air resulted in large temperature differences in heat exchange, necessitating dense heatsinks with energy-intensive fans and refrigeration units to keep chip temperatures under control.

"Direct Liquid Cooling" (DLC) was introduced to solve this problem.


% maybe this needs to go somewhere else, like introducing what the project is?
Whilst there is a growing consensus that technological innovation remains insufficient to reconcile the inherent contradictions between finite planetary boundaries and an economic system reliant on infinite growth [@hickelLessMoreHow2022], without broader societal reform it is the only tool we have to reduce emissions and environmental impact. To avoid rebound effects, a holistic assessment of the economic/environmental tradeoff must be made for all proposed mitigations. Where the economic benefits exceed the reduction in environmental impact, increased growth is likely to result in a net environmental harm.

% any proposed change to reduce emissions impact needs to have considered this, and provide a greater emissions benefit than the economic benefit.