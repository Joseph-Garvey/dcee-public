# Heat Recovery
Whilst it is broadly agreed that heat recovery has significant potential to lower the environmental impact of DC facilities, whether heat should be reused, or converted back into electricity for use within the DC remains a contested topic. Reuse and conversion differ primarily in their emissions impact, ease of implementation and economic considerations. For both options, the environmental impact of their implementation must be considered and weighed against the impact they displace.

***Heat reuse*** supplies heat to a process which would otherwise obtain heat from another, more emissions intensive process. Common examples include industrial processes and domestic heating. The amount of heat which can be recovered is limited by the losses between the facility and the process consuming heat and the "match" between the process supplying and consuming the waste heat. 

An ideal match is a process whose heat requirements, in temperature, quantity and time of day match the DC heat output. In reality, it is often difficult to find a match. 

DC operators may wish to optimise for construction cost, proximity to infrastructure (eg. power, networking) and the availability of cheap energy, land, skilled labour and water. Adding in the consideration of possible heat consumers adds complexity. High transmission costs and losses may be incurred as other factors may be considered more important to the operator.

Demand can be highly seasonal (eg. district heating) and without a thermal equivalent to the electricity market, signficant coordination is required between the heat supplier and consumer. Frameworks for analysing temporal match have been devised by [@luoDecisionSupportSystem2019]. This coordination places an additional constraint on the operations of both parties and is likely to prove a significant barrier to implementation in the face of ever more rapid construction of hyperscale DCs to meet AI demand. Furthermore, in instances where supply exceeds demand, the facility must retain excess cooling capacity. Likewise, the consumer must retain excess supply. This increases the cost & complexity whilst reducing the potential emissions benefit.

%cite time mismatch%
%The considerations for heat reuse have been written about at length by::.... (the majority of literature)%
%Is this actually better than what I originally wrote? It's mostly just longer / more obvious%

***Converting waste heat into electricity*** can be performed entirely within the facility and is thus not subject to the same operational constraints. Instead, it is limited by the efficiency with which the waste heat can be converted into electricity. As a result, substantially less waste heat can be recovered but "recycled" energy can immediately displace generation that would otherwise be required.

%yea im not sure this is better, i might just be waffling here.%

Whilst the emissions argument for both cases is relatively simple, being the difference between displaced generation of electricity or heat and the emissions created in implementation, the economic argument is much more difficult. In addition to the practical considerations, ambiguities in estimating the OPEX + CAPEX required to implement and in the valuation of waste heat reduce confidence in heat recovery.

Whilst converted electricity can be priced at the local rate the operator would pay, waste heat reuse requires the use of metrics such as the "economic value of heat" [@zimmermannAquasarHotWater2012]. This is the localised cost to produce the same heat with fossil fuels, but could be expanded to include other methods of heat generation such as concentrated solar power or heat pumps. The equations below have been adapted from the original definitions.

```{math}
V_H \text{ Value of Heat }= \frac{\text{Cost of heat production to consumer (kWh)}}{C_{DC} \text{ Cost to DC facility of producing heat (kWh)}}
```
```{math}
C_{DC} = \frac{\text{Cost of electricity (kWh)}}{\text{Heat Recovery Efficiency}}
```
```{figure} img/waste_heat_value.png
:name: fig-waste-heat-value
:align: center

Proposed value of recovered heat according to the framework of Zimmerman et. Al [@zimmermannAquasarHotWater2012]
```

% have I made the point I actually wanted to make here??? %

% could also add the stuff about transmission losses and how its not as simple as 60C is 60C