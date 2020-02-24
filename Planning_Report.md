## Abstract

This project will address the 2018 AiChE design problem to perform a cost analysis on the production of dimethyl ether (DME) as an alternative transportation fuel. DME is an enticing fuel source because it has zero particulate emissions due to its lack of carbon to carbon bonds. DME can also be produced from a variety of sources including sustainable biomass, municipal solid waste, natural gas, or methanol, which will be explored in this report. Key deliverables in this project include a DME production rate of 250,000 US gal/day with a minimum purity of 98.5 mass% and a cost analysis, including calculations for the NPV and ROR. 

## Block Flow Diagram

![Block Flow Diagram](BFD.PNG)

![](485Projectcalcs.png) (change calcs)

## Reaction Kinetics Data

The AiChE prompt states that solid catalysts are suggested in the literature so we will start with the gamma-alumina oxide catalyst described in the prompt. The textbook also uses an amorphous alumina catalyst for a gas phase reaction of DME. 

Above 250C the rate equation is given by: <br>
<a href="https://www.codecogs.com/eqnedit.php?latex=-r_{methanol}=&space;k_{0}&space;exp&space;\frac{-E_{0}}{RT}p_{methanol}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?-r_{methanol}=&space;k_{0}&space;exp&space;\frac{-E_{0}}{RT}p_{methanol}" title="-r_{methanol}= k_{0} exp \frac{-E_{0}}{RT}p_{methanol}" /></a>

where <img src="https://latex.codecogs.com/gif.latex?k_{0}" title="k_{0}" /> = 1.21e6 kmol/(m^3cat.h.kPa), <img src="https://latex.codecogs.com/gif.latex?E_{0}" title="E_{0}" /> = 80.48 kJ/mol, and <img src="https://latex.codecogs.com/gif.latex?p_{methanol}" title="p_{methanol}" /> is the partial pressure of methanol in kPa. 

Additional kinetic data is provided in the prompt for the forward and reverse gas phase reaction: 
![KineticData](kinetic_data.png)

![](\kinetic_data.png)
![Kinetic Data](kinetic_data2.JPG)

## Thermodynamics Package and Simulation information
![ThermoSelection](ThermoPackageSelection1.jpg)<br>
![ThermoSelection](ThermoPackageSelection2.jpg)<br>

For selection of a thermodynamic package of our process we are using the package selection flow chart shown to us in class provided by http://www.cchem.berkeley.edu/cbe150b/docs/VLE/Guidelines.pdf .  Our three chemical compounds are methanol, dimethyl ether, and water.  Since water is polar, we choose the polar direction on the first figure, then the non-electrolyte path since none of our compounds are electrolytes. On figure 2 there are two paths.  In our preliminary reading on the topic of dimethyle ether production we have seen plants that operate above 10 bar, which makes sense to increase concentration of reactants in the gas phase.  However, since we do not have a fully developed cost analysis of the plant we do not know at this time if the extra cost of material to handle gases above 10 bar would be offset or exceeding by the added production profit of dimethyl ether.  Due to this, we are proposing two different thermodynamic package methods based on our later analysis of cost efficiency, with NRTL being our choice for pressures <10 bar, and Peng-Robinson our choice for pressures >10 bar.

## Order of Magnitude Estimate of Design Cost

From calculations shown in Block Flow Diagram section above, overall material flow is as follows:
- Methanol: 693 kmol/hr
- DME: 629 kmol/hr

From Table 8.4:
- Methanol: 0.672 $/kg
- DME: 0.841 $/kg

Using the following molecular weights:
- Methanol: 32.04 kg/kmol
- DME: 74.12 kg/kmol


Order of Magnitude Estimate of Design Cost:

Profit/hr = (629 kmol/hr DME) * (0.841 $/kg DME) * (74.12 kg/kmol DME) - (693 kmol/hr MeOH) * (0.672 $/kg MeOH) * (32.04 kg/kmol MeOH) = **2.43e4 $/hr**

  Profit/year = Profit/hr * 8760 [hr/year] = **2.13e8 $/year**
