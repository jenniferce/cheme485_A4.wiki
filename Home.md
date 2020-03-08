## Introduction

Welcome to the cheme485_A4 wiki!

This project will address the 2018 AIChE design problem to perform a cost analysis on the production of dimethyl ether (DME) as an alternative transportation fuel. DME is an enticing fuel source because it has zero particulate emissions due to its lack of carbon to carbon bonds. DME can also be produced from a variety of sources including sustainable biomass, municipal solid waste, natural gas, or methanol, which will be explored in this report. Key deliverables in this project include a DME production rate of 250,000 US gal/day with a minimum purity of 98.5 mass% and a cost analysis, including calculations for the NPV and ROR.

## Concept Diagram

![Concept Diagram for DME Process](concept_diagram.PNG)
**Figure 1: DME Concept Diagram**

## Block Flow Diagram

![Block Flow Diagram for DME Process](BFD.PNG)
**Figure 2: DME Block Flow Diagram**

## PFD

![Equipment Labels](Equipment_labels.PNG)
![Process Flow Diagram](Visio_PFD_updated.PNG)
**Figure 3: DME Process Flow Diagram**
<br> <br>


**Table 1: Stream Table for Unit 400**
![Stream Table](stream_table.PNG)


**Table 2: Utility Summary for Unit 400**
![Utility Summary](utility_summary.PNG)


**Table 3: Major Equipment Summary for Unit 400**
![Heat Exchangers](heat_exchangers.PNG)
![Pumps, Reactors, Towers](pumps_reactors_towers.PNG)
![Vessels](vessels.PNG)

Note: Details for Equipment Summary calculations located in Calculations section below


**Aspen PFD and Stream Table**

![](https://github.com/jenniferce/cheme485_A4/blob/master/AspenFlowSnip.JPG)
![](https://github.com/jenniferce/cheme485_A4/blob/master/AspenStreamTable.JPG)


**Reactor catalyst input:**

![](https://github.com/jenniferce/cheme485_A4/blob/master/Catalyst.JPG)


**Reaction inputs:**

![](https://github.com/jenniferce/cheme485_A4/blob/master/Kinetics.JPG)
![](https://github.com/jenniferce/cheme485_A4/blob/master/Equilibrium.JPG)


**T-401 inputs:**

![](https://github.com/jenniferce/cheme485_A4/blob/master/T-401Config.JPG)
![](https://github.com/jenniferce/cheme485_A4/blob/master/T-401Stages.JPG)


**T-402 inputs:**

![](https://github.com/jenniferce/cheme485_A4/blob/master/T-402Config.JPG)
![](https://github.com/jenniferce/cheme485_A4/blob/master/T-402Stages.JPG)


## Decision Process
To design the process flow diagram included in this project, the following decisions were made regarding stream and equipment parameters. Justification for each decision is provided as well as a summary of chosen parameters at the end of this section.

Decisions made:
1. Thermodynamic package for simulation
    - **Peng Robinson with WS**
    - Due to presence of polar components and chosen pressure > 10 bar (decision process below) used Peng-Robinson with WS
2. Catalyst type
    - **Solid Gamma Alumina Catalyst**
    - Chose solid catalyst due to temperature flexibility (suitable for high temperatures, our reaction is exothermic and kinetics favor high temperature) and recommendation of solid catalyst use in literature [1].
3. Phase of reaction
    - **Gas phase**
    - Due to choice of solid catalyst, gas phase reaction was chosen
4. Reactor Parameters
    - Temperature
      - **250 C**
      - Kinetics data for chosen solid catalyst have a lower limit of application of 250 C. Our reaction is exothermic, and is equilibrium limited at high temperatures, however reaction kinetics favor high temperature. In order to determine our desired reaction temperature, we modeled our reactor in Aspen at 250 C, observed the conversion of methanol, and then modeled our reactor at 260, 270, and 280 C. We observed a decrease in methanol conversion as temperature increased. Therefore, we chose 250 C as our reaction temperature.
    - Pressure
      - **11 bar**
      - This is a gas phase reaction, therefore reaction rate is increased at higher reaction pressures due to higher partial pressures of reactants. Due to this, we decided on a pressure of 11 bar.
    - Type of reactor
      - **Packed bed reactor**
      - Due to the choice of a solid catalyst, we used a packed bed reactor as this provides vapor-catalyst contact needed for the reaction to proceed.
    - Adiabatic reactor
      - We chose to model our reactor in Aspen as an adiabatic reactor due to the exothermic nature of our reaction, that will cause the temperature in the reactor to increase as the reaction proceeds, making a constant temperature model unrealistic. Alternatively, we could have chosen to use a cooling fluid in our reactor, however in an effort to design the most cost efficient and simple process, we decided to use a cooler in between two reactors and an adiabatic model.
    - Reactor length, diameter
      - **L = 9.3 m, D = 2 m**
      - We chose a reactor height of 9.3 meters and a diameter of 2 meters based on flow requirements of the reactant feed stream in comparison to example processes in Appendix B of Turton. These specifications allow for sufficient flow to pass into the reactor while minimizing its cost.
    - Reactors in series
      - We chose to implement two reactors in series to achieve a higher conversion of methanol. To maintain a low reaction temperature based on the exothermic nature of the reaction, we included a cooler in between the two reactors.
5. Reactor feed preparation
    - To achieve the 250 C reactor inlet temperature, we implemented two heat exchangers in series prior to the reactor. This design scheme was chosen over using a fired heater to increase the reactor inlet temperature because it was drastically cheaper.
    - To achieve the 11 bar reaction pressure, we pumped the liquid methanol and recycle feed to desired pressure.
6. Separator feed preparation
    - We chose to use a heat exchanger (cooler) following the two reactors in series to lower the temperature sufficiently enough for entry to the first separator, T-401.
7. Separation design
    - Our three process components have very different volatilities. At 1 atm:
      - DME BP = -24 C
      - Methanol BP = 64.7 C
      - Water BP = 100 C
    - DME has the largest difference in boiling point from the other components, therefore this is the easiest separation to perform, and is done first.
    - We are separating three components, and therefore need two separators (N-1 separators for N components)
    - After DME is separated off the top of T-401, it is collected as product, and the methanol and water are fed into T-402 for separation. Because methanol and water are easily separated based off of their differences in boiling points, there are very little contaminants in the methanol recycle stream, and it is easily recycled back into the process to react again. The wastewater stream comes off the bottom of the separator and is treated in a wastewater treatment plant. This stream contains very little methanol and should be relatively easy to process.
8. Recycle design
    - Our methanol stream is mostly separated from the other components, therefore can be recycled back into the process relatively easy, as mentioned in the previous section.

## Equipment Costing

![Equipment Costing 1](eq_cost1.PNG)
![Equipment Costing 2](eq_cost2.PNG)

Notes:
- assume max cw pressure 1 barg
- assume max mps pressure 14 barg
- assume max hps pressure 49 barg
- Packed bed reactors are modeled as shell and tube heat exchangers

## Utilities Costing

![Utilities Cost 1](ut_cost1.PNG)
![Utilities Cost 2](ut_cost2.PNG)

Notes:
- Reactors R-401 and R-402 costed as S&T heat exchangers, however no utility is used, specified a 'custom utility' with 0 duty

## Cost analysis
### Cost of Operating Labor
Nnp = 12 <br>
NOL = (6.29 + 0.23Nnp)^0.5 = 3.01 <br>
Number of operators = NOL*4.5 = 13.54 = 14 <br>
Operator salary = $59,580 (2010 value from Turton) <br>
Cost of operting labor = $834,120 per year <br>

### Cost of Catalyst
- Use $ 4.65 /lb [1]
- Use 12 month catalyst life [1]
- Use reactor volume
- Obtain kg/hr flow rate, input into CAPCOST

![](Catalyst_costing.PNG)

### Materials Costing

![Materials Costing](material_costing.PNG)

Note:
- To approximate water treatment costs, secondary wastewater treatment used with above quantity of dilution water.
- Catalyst costing as detailed above in 'Cost of Catalyst'

### Cost of Manufacturing

![Cost of Manufacturing 1](comd1.PNG)
![Cost of Manufacturing 2](comd2.PNG)

Note:
- Used default cost of land from CAPCOST
- Used default taxation rate
- Used interest rate of 8% [1]
- Used salvage value as 10% of FCI
- Used calculated value of cost of operating labor
- Used project life of 20 years [1]


## Calculations

**Equipment Summary Calculations**

Heat Exchangers
-	Heat duty, Q, obtained from Aspen simulation
-	Heat exchanger area obtained using Q=UAdTlm
![Heat Exchanger Sizing](xer_sizing.PNG)
-	Maximum pressure calculated using pressure vessel heuristic:
  - Design pressure is 10% bar over maximum operating pressure, maximum operating pressure is 1.7 bar above normal operating pressure

Pumps
-	All pumps will be costed and designed as centrifugal
-	All pumps modeled as 80% efficient
-	Pump powers obtained from Aspen simulation
-	Reflux pump powers obtained from a supplementary Aspen simulation incorporating the reflux flow rates, inlet and outlet pressure, and pump efficiency of 80%

Reactors
-	Chose to model reactor as a packed bed
-	Maximum pressure calculated using pressure vessel heuristic:
    - Design pressure is 10% bar over maximum operating pressure, maximum operating pressure is 1.7 bar above normal operating pressure

Towers
-	Chose 0.5 m spacing between trays based on heuristic
-	Diameter was arbitrarily chosen to be below heuristic of L/D < 30, our L/D = 7

Vessels
-	V-401 is a storage vessel, and therefore we used storage vessel heuristics for sizing
    - Heuristic for vessel volume – vessel should hold enough reactant to last between shipments
    - We assumed a daily shipment of methanol. Our plant uses 6,368 gal/day of methanol based on plant feed. To err on the large side, our vessel has a volume of 9,000 gallons, or 34.11 m^3
    - Length and diameter determined using L/D = 3
-	V-402 and V-403 are reflux drum. To size these we used the heuristic that reflux drums typically have a liquid holdup of 5 minutes when half full.
    - Using reflux flow rates obtained in Aspen simulation, calculated volumes
    - Using L/D = 3, calculated diameter and length of vessels


## References

[1] Production and Cost Analysis of Dimethyl Ether for Transportation. (2017, June 19). Retrieved March 2, 2020, from https://www.aiche.org/sites/default/files/node/aiche-student-design-competition/production_and_cost_analysis_of_dimethyl_ether_for_transportation.pdf
