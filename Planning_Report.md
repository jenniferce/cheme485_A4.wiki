## Abstract

## Block Flow Diagram

![Block Flow Diagram](BFD.PNG)

(description of how we got this --> ask chad about calculations?)

![](485Projectcalcs.png) (change calcs)

## Reaction Kinetics Data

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
