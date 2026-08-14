
The following is a brief on determining the pyrogen mass of the igniter for HX-1, analytically. This does not focus on the utilization of the F-H Solid Motor method.

# What type of igniters?
As of 8/14/2026 we have two options: dual stage e-match + Ammonium Perchlorate with an HTPB binder, or a F-H class solid motor that will be broken into and placed at the head. 

#### Why did we go with dual stage, etc?
To understand our decision we must first look into the setup architecture. 

There are three types of setups: Single, double, and triple stage. 

* A single stage is usually the cheapest to build. Usually people would use Black Powder (BP) and Nichrome/Thermite. 
	* Nichrome or Thermite are the initiators and the BP is the actual pyrotechnic charge. 
	* The issue with this setup is that there is a big risk of something called a hang fire - a delayed explosion. 
	* To avoid a hang fire we can treat this method as a characterization tool rather than an official test tool.
* A dual stage usually consists of an e-match and a HTPB pellet. This is a standard. 
	* E-matches give fast, reliable, low current initiation
	* The HTPB booster burns enough to establish a flame front of the paraffin. 
	* A lot of teams like Purdue, USC, and McGill used a similar setup. 
* A tri-stage usually consists of e-match, booster, and a larger pyrogen. This is to add a redundancy.
	* This is significantly useful competition flights.

Now it is important to note there are fears of trying to utilize HTPB because of its known dangers. Hence there is a secondary option, where we use part of a F-H solid motor to start ignition. This is also something that the McGill Rocketry team has done. 

It is also important to note, that we need Ammonium Perchlorate because HTPB alone is not oxidized. Hence HTPB acts as a binder in this scenario.

Outside of university teams, there are plenty of usages of this dual stage (e-match+AP/HTPB) architecture. The following are the resources used to make the determination.
* US Patent 3518828A. Inventors Bradford and Jones 1968 US Air Force. This is a textbook description of what a dual-stage igniter does.
* US Patent 5579636. Inventor G. Rosenfield, 1995. This document covers the black powder charge as an igniter at the head of the chamber. This is essentially a commercial design.
* Forward Igniter by John Coker (jcrocket.com) This an excellent, plain-language explanation of the e-match + pyrogen setup. It also gives a brief on what Pyrogen mixes actually do once lit. 

### Pyrogen Mass Determination

Assumptions based off of the CAD and previous decisions:
1) ammonium perchlorate oxidizer + HTPB binder + e-match; dual stage.
2) grain inner diameter: 0.585 in.
3) grain outer diameter: 1.308 in.
4) grain length: 4.720 - 4.898 in.
5) distance from grain to injector: 1.970 in (min)

With those assumptions in mind we can look to the math, physics, and chemistry of the setup.

#### Step 1: Heat Conduction into the Wax.
The governing equation for this is to look into Fourier's Law of conduction and conservation of energy. 

With a proper understanding one can determine the following 1-D heat diffusion equation:

$$ \frac{\partial T}{\partial t} = \alpha (\frac{\partial^2 T}{\partial x^2}), \alpha \equiv \frac{k}{\rho c_\rho}$$

Quick notes on the variables:
* x: depth into wax from surface. 
	* This face is closer to the injector, not the throat.
* k: thermal conductivity
* $\rho$: density
* $c_\rho$ specific heat
* $\alpha$: thermal diffusivity

ref. Fundamentals of Heat & Mass Transfer, check it out in [REF-000 References](REF-000%20References.md)

#### Step 2: Type and Boundary Conditions

To do this math, we can treat the paraffin wax grain as a semi-infinite solid. Why?

1) The ignition is potentially a fraction of a second (for the sake of calculation, I put down 0.2 seconds)
2) With this ignition, the heat from it will penetrate millimeters into the way, not the full grain thickness.
3) Thus it would be easy to treat it like an infinitely thick slab in relevance to the energy absorbed by the surface/face. 

Boundary Conditions:
1) The heat onto the wax depends on gas temp, convective heat transfer (h), & radiation
2) This is assuming that the surface is instantaneously clamped to some ignition/Flame temperature $T_S$ at t = 0, and held there.

#### Continuing the Math
Let us start with the diffusion equation: $∂T/∂t = α (∂²T/∂x²)$

1) We can use the similarity substitution $η = x / (2√(αt))$
	1) because there is no natural length scale in a semi-infinite domain
	2) Also you can collapse/combine two independent variables - x and t - into one combined variable. 
2) Substituting $T(x,t)=θ(η)$ into the PDE, turns into ODE in $η$. Thus we get the first order ODE, θ" + 2ηθ' = 0.
3) The first order ode is solved by separation of variables, and thus we learn that $\theta^\prime \propto  e^{-\eta^2}$. 
4) We integrate again, and apply the boundary/initial conditions.
	1) boundary/initial conditions: 
		1) $\theta = T_S$ at $\eta = 0$
		2) $\theta \rightarrow T_0$,  $\eta \rightarrow \infty$
	2) With the applied boundary conditions we get: $\theta(\eta) = T_s - (T_s - T_0)\text{erf}(\eta)$
		1) Note: erf is gauss the gauss error function ($\text{erf}(z) = (\frac{2}{\sqrt\pi})\int_{0}^{z}e^{-u^2} \ \text{du}$) which is the anti-derivative of gaussian $e^{-\eta^2}$ that comes from solving the ODE.
5) Substituting $\eta = \frac{x}{2\sqrt{\alpha t}}$ into the $\text{erf}(\eta)$ gets us:
	1) $T(x,t) = T_s - (T_s - T_0)\text{erf}(\frac{x}{2\sqrt{\alpha t}})$
6) Now we can determine the Surface Heat Flux
	1) Differentiate and apply Fourier's law at x = , giving/transferring the instantaneous heat flux into the solid:
	2) $q\prime\prime = \frac{k(T_s - T_0)}{\sqrt{\pi\alpha t}}$
7) Now we can look to the total energy absorbed per unit area over ignition time ($t_{ign}$).
	1) Simply integrate the flux over time:
	2) $Q\prime\prime = \int_{0}^{t_{ign}} q\prime\prime(\tau)d\tau = \frac{k(T_s - T_0)}{\sqrt{\pi\alpha}}\cdot2\sqrt{t_{ign}} = 2\rho c_p(T_s - T_0)\sqrt{\frac{\alpha t_{ign}}{\pi}}$
	3) note: $k = \alpha\rho c_p$ and can be used to substitute $k$.
8) 


#### Mass determination & Chemistry
This part is to focus on the conservation of energy. The pyrogen should release chemical energy when it burns:

$$
E_chem = m_{ign} \cdot \Delta H_{c,ign}
$$

where, $\Delta H_{c,ign}$ is the specific heat of combustion of the AP/HTPB grain in J/G. 

It is important to realize that only a fraction of $\eta_{transfer}$ actually reaches the wax surface as absorbed heat. The rest will probably heat the pre-chamber gas, radiating elsewhere, and escaping toward the injector, etc:

$$
Q_{req} = \eta_{transfer} \cdot m_{ign} \cdot \Delta H_{c,ign} \Rightarrow m_{ign} = \frac{Q_{req}}{\eta_{transfer}\cdot\Delta H_{c,ign}}
$$
where $Q_req = Q'' \times A_{face}$, is the total energy needed over the entire ignition zone area.

It is also important to realize that the actual value of $\eta_{transfer}$ is not derivable from first principles - it depends on jet geometry, standoff, and confinement. Teams usually back it out from test data. 

So with the numbers:
* $A_{face} = 6.93 cm^2$ this is from the grain OD/ID
* $\rho = 900 kg/m^3$
* $c_p = 2500 J/{kg\cdot K}$
* $\Delta T = 350 K$
* $\alpha = 1.1 \times 10^{-7} m^2/s$
* $t_{ign} = 0.2s$
we can determine the necessary values: 
$$
Q" = 2(900)(2500)(350)\sqrt{\frac{(1.1\times10^{-7})(0.2)}{\pi}} \approx 1.32 \times 10^5 J/m^2
$$

$$
Q_{req} = Q" \times A_{face} \approx 1.32\times 10^5 \times 6.93\times10^{-4} \approx 91.5 J
$$

With this estimation, we can see what mass we want based on a few $\eta_{transfer}$ scenarios and the 1.97" standoff. 

| $\eta_{\text{transfer}}$          | $m_{\text{ign}}$ |
| :-------------------------------- | :--------------- |
| 10% (close-coupled, optimistic)   | 0.18 g           |
| 5% (moderate standoff loss)       | 0.37 g           |
| 3% (conservative, full 1.97" gap) | 0.61 g           |