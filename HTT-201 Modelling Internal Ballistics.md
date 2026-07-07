#draft
The internal ballistics calculates the regression rate (in other words the fuel injection rate) of the combustion chamber as a function of the oxidizer flow into the chamber. This is the starting point of engine sizing and design and is a critical phase of parametric modelling of the chamber.

The empirical steady state regression formula of the internal ballistics of a hybrid rocket engine takes the form of (R.Humble Space propulsion Elements)

$$\dot r = aG^nx^m$$

Where $r$ is the bore radius $x$ is the length along the chamber, $a, n$ & $m$ are empirical constants, and $G$  is the mass flux rate as defined by the equations.

$$G=\frac{\dot m}{A}$$

This relation can be directly derived from the first principles, namely solely through convection and assuming the Reynolds analogy which assumes that heat transfer is proportional to fluid velocity which is generally true given that the deflagration reaction occurs within the boundary layer of the fluid which has been experimentally shown.

![Schlieren Photograph of Boundary Layer](doc_assets/Pasted%20image%2020260706191458.png)

Generally this shows that the fuel grain regression is primarily driven through convection as opposed to radiation for low oxidizer mass flux (which as a reminder generally becomes true as the chamber size _increases_ so for small engines we can neglect this effect).

![Radiation Effect on fuel regression rate](doc_assets/Pasted%20image%2020260706191556.png)

The formula cannot be explicitly solved. This is because the total mass flux rate is a function of the fuel mass flux, which is in itself a function the regression rate.

$$G=G_o+G_f(\dot r)$$

As such calculation must be done recursively. In order to do this first assume that the fuel mass flux is zero, using the current chamber radius and oxidizer mass flow calculate what the regression rate should be, then use that to calculate a new mass flux until values converge before integrating the radius.

![Burning rate contour](doc_assets/Pasted%20image%2020260706191623.png)

On top of integrating the regression rate over the time and the length of the chamber, the actual calculations become highly coupled with a system which is difficult to troubleshoot and fit parameters to given data. Simplified models are used in order to determine these empirical constant and to give first order estimates of solutions by making various assumptions.

If we look at the result, one simplification we can make is to use the average port diameter as the port diameter is relatively stable throughout the burn. This is because the aforementioned formula is a closed feedback loop : While the port down the length of the fuel grain burns slower, in turn its area grows less resulting in a increase in mass flux relative to the front of the fuel grain, resulting in an increase in reactivity. As such assuming that the port diameter will not change over the length is a reasonable assumption. With this assumption we can find a closed form solution through integration that results in a function of regression rate solely as a function of mean diameter and oxidizer mass flux in terms of the same parameters as the more complex model (a, n, m, and x=L of combustion chamber).
$$\dot r_{avg}=\frac{a}{1+m}G_o^nx^m\left(1+\frac{2n\left(\frac{a}{1+m}\right)\rho x^{1+m}}{D_{H_{avg}}G_o^{1-n}}\right)$$
However, since the everything else is constant it is most commonly bundled up into new coefficients a, and n in most studies fit to the overly simplified equation.
$$\dot r = aG_o^n$$
