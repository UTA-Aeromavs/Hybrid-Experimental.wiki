Requires 
[[HTT-004 Non Destructive Feed Hydrostat Test]]

## Cold Flow Test & Procedure 

### CFT.1 Purpose of the Cold Flow Test

The Cold Flow Test (CFT) validates the fuel system and engine setup under controlled conditions before conducting combustion tests. By using nitrous oxide as a non-combustible oxidizer, the test simulates real operating conditions without explosive risk – allowing engineers to troubleshoot safely and cost-effectively. 

The CFT achieves several critical objectives. First, it sizes fuel injectors and verifies that all components are properly assembled and functional. Second, it confirms that flow rates, pressure drops, and timing parameters meet specifications. Third, it identifies potential issues such as blockages, contamination in fuel lines, design flaws, and structural weaknesses. Finally, it validates control systems and instrumentation accuracy. 

During the test, the CFT establishes baseline performance data including pressure drops, flow patterns, temperature changes, and mass flow rates. This data serves two purposes: it can be compared against theoretical models to validate design assumptions, and it allows engineers to calibrate sensors and testing equipment before hot fire testing.

### CFT.2 Required Tools
The following tools will be signed and checked off on the physical copy of the Cold Flow Testing Checklist.  

- Trailer
- Filled Nitrous Tank 
- Nitrous Tank Holder on Trailer
- Electronics Box (NEMA/Wood Box)
	- Should be attached to Nitrous Tank Holder
	- Should have electronics and wiring set in box prior to test day 
- Test Stand 
- Nitrous Feed Line System 
- Pressure Transducers 
- Multimeter 
- Gas Sensors
	- Honeywell Sensor
	- Toptes Sensor
- Electrical Tape 
- Wire Stripper 
- Crimping Tool 
- Spare power cables between power supply and microcontrollers 
- Spare Microcontroller (HELTEK ESP 32) 
- Solid Core Wire 
- Wire Cutter
- Pipe Dope 
- Teflon Tape (PTFE) 
	- Heat Based
- 2x Adjustable Crescent Wrench 
- Pipe Wrench 
- Duct Tape 
- Paracord 
- Multiple Zip Ties 
- Clamp 
- Hex Headset
- Allen Key Set 
- Buckets 
- Cold Water 
- Linear Actuator
- Scale for Tank 
- Combustion Chamber
- Actuators
- Load sensor
- Blast Shield

Emergency Equipment and PPE
* First Aid Kit
* Masks
* PPE
	* Eye Glasses
	* Nitrile gloves
* Fire Extinguisher

Parts Used at the Test: 


### CFT.3 Design Requirements Assessed
Remembering the goal of the CFT, the system has a few designs being assessed. 

- Lack of unexpected Pressure drops across the system 
- No leaks
- If unexpected Pressure Drops/leaks occur, the cutoff valves need to function smoothly  
- Reading the mass change across the blowdown time to read mass flow rate and determine the injector size. 
- Can the knots on the rope for the Nitrous Tank hold during the test? 
- Optimal Injector Size for Hot fire  
	- Injector sizing is a critical step in hybrid engine development, as the injector directly governs oxidizer mass flow rate — and by extension, the O/F ratio and chamber pressure. Any deviation from the design sizing will cause the engine to miss its performance targets. Compounding this is the fact that the discharge coefficient (Cd) cannot be reliably determined through analysis alone, as it is highly sensitive to injector geometry, surface finish, and inlet conditions. Empirical measurement is therefore necessary to characterize actual flow behavior. Finally, cold flow provides direct validation of the injector pressure drop (ΔP), confirming that it meets the minimum threshold required to sustain stable combustion.

### CFT.4 Pass/Fail Criterion
* Did the system hold pressure with water passing through and not leak or experience other failures?
* Was the pressure held at 1000 psi? \[Pass / Fail]
* Summary of Hydrostatic test:
	* What is the Hydrostatic test? The purpose is to ensure that all components in the configuration can maintain pressure during the subsequent cold-flow test. The procedure involves cleaning all parts, then circulating water through the system at the specified pressure rating. The system is monitored for leaks and backflow at all connection points. If the system hold pressure without leaks, its dried thoroughly without disassembly and can proceed to the Cold Flow Test.
	* Summary: Summary

* Electronics Validation
	* Signal Acknowledgement Packets
	* Data Collection 
	* Automated Testing regime (connect to all system)
		* Are all systems functional?
			* Servos
			* Solenoid
	* Ensure Pressure Transducer Calibrated
		1. Using the hydrostatic test, hold to various test pressures leading up to 800 psi 
		2. Each pump should increase between 50 – 100 psi.  
		3. Record the various pressures down, and respective voltage values 
		4. Plot in excel, to create function of 1st order (linear) – ideally what fits the function best 
		5. Take reading in the cold flow \[Pass/Fail]
* Materials Packed?
	* Check the Material Packing SOP: \[ PASS / FAIL ]
* RSO Approval \[Pass / Fail ]
* N2O Acquisition prior to test day \[pass / fail]
* Mechanics
	* Can the system hold 1000 psi? \[PASS / FAIL]
	* Is the MTS secure? \[PASS / FAIL]
	* Are all components on the MTS Secure and immovable for the testing phase? \[PASS / FAIL]
* Cold Flow PASS / FAIL Criterion
	* Mass Flow rate verification:
		* Is this mass flow rate verifiable
		* Is the Linear actuator able to move to set positions?
	* Discharge Coefficient Verification  \[Pass / FAIL]
		* mdot_actual  / mdot_ideal
	* Pressure and Temperature monitoring \[PASS / FAIL]

### CFT.5 Flight Deck & Required Personnel
The roles of the Flight Deck and personnel are not restricted to club roles. This is to ensure that all knowledgeable personnel are applied efficiently.

#### Flight Deck
While all members are outside of the exclusion zone for the test, the members of the flight deck are the only personnel operating the test equipment during the tests.

##### Test Manager (TM)
Will ensure the team follows standard, emergency, and safety procedures as setup and tests are performed. Team will progress through the test at the order/discretion of the Test Manager. Test Manager will cancel test if any Pass/Fail criterion fails or if a Standard Procedure is unable to be completed.

##### Mechanics Field Technician 1 (MT1)
Lead Mechanics Technician on site. Performs mechanical Setup and monitors mechanical system during testing for failure points. Will perform on site fixes prior to any tests if safe to do so with approval from the Test Manager

##### Electronics Field Technician 1 (ET1)
Lead Electronics Technician on site. Performs electrical systems setup and monitors electrical system during testing for failure points. Will send radio command to system on-board computers to initiate and shut down tests. Will perform on site fixes prior to any tests if safe to do so with approval from Test Manager. 

==================================================================

#### Supporting Technicians
All of the members who assist in the setup, and clean up of the equipment, providing their support and expertise when needed. 

##### Mechanics Field Technician 2 (MT2)
Assists MT1 with the mechanical setup and monitoring the system during testing for failure points. Will assist in performing on sites prior to any tests if safe to do so with approval from the Test Manager. 

##### Electronics Field Technician 2 (ET2)
Assists ET 1 with electrical system setup and monitoring electrical system during testing for failure points. Will perform on site fixes prior to any tests if safe to do so with approval from the Test Manager.

##### Support Technicians
Will support the other roles by filling in gaps. Helps with the movement of equipment and safety too. Consists of other members not participating in the roles listed above.


### CFT.6 Standard Procedure
Personnel responsible for each step is denoted in parenthesis next to the checkbox. 

1. IF all team members are required, step will denote (ALL).
2. IF multiple personnel are required, step will denote (+) between roles
3. If step does not require a specific person, such as transporting equipment to the MTS, step will denote (# Other).

#### Beginning of the Standard Procedure
1) (TM) Check in with the RSO and communicate the CFT plan
2) (TM) Work with RSO to determine appropriate test stand location
	1) Test location should consider:
		1) Distance from possible safety lines
		2) Wind direction and speed 
		3) Orientation test stand is placed 
		4) Shade for Nitrous tank: For the test it was not required, the temperature was below 70 degrees and the sun was setting
3) (TM)Ensure nitrous manual valve is in the closed position.
4) (TM) Denote Safety Line for test site and communicate marking to team members
	1) Safety Line should consider 
		1) Distance from Nitrous Outlet
		2) Wind direction and speed 
		3) Orientation test stand is placed
		4) For the Flight Deck to also be a specified distance away approved by the RSO.
5) Ensure all Personnel are wearing proper PPE: masks, gloves, and safety glasses.
6) (TM + SP) Ensure pre-determined people have GAS Sensors and are functioning. 
	1) TOPTES  and Honeywell
	2) During testing period, the TM will make sure Nitrous is cleared by slowly approaching the MTS after dedicated time. 
7) ALL) Perform Foreign Object Debris (FOD) walk around area around test area
	1) Full Personnel Job
	2) Systemically walk through test area together and remove obstructions like branches, rocks, trash, and/or other debris.
		1) Best practice: Line up shoulder-to-shoulder and walk together to cover the full area without gaps
	3) Perform same check for path between safety line and test area to ensure no tripping hazards when transporting the MTS
8) (ST) Setup cameras for remotely viewing gauges.
9) (ET1) Ensure backup laptop has required programs prior to test. 
10) (ET1) Confirm primary laptop used to send commands is charged and working
	* If NOT working:
		* Switch to backup laptop and reconfirm
11) (ET1 + MT1) Ensure the Linear actuator is functioning
	* If FAILED, stop the test and conduct a fix. 
12) (ET1 + MT1) Ensure the solenoids and actuators for both main and dump line are functioning
	* If FAILED, stop the test and conduct a fix.
13) (MT1 + MT2)Ensure the Nitrous Tank is secure to the weight system.
	* If FAILED, stop the test and conduct a fix.
14) (ET1) Ensure data measurements from Weight system are read and accurate
	* If FAILED, stop the test and conduct a fix.
15) (MT1 + MT2) Ensure all feed lines are secure and NOT leaking
	* If failed, stop the test and conduct a fix. 
16) (TM + ET1) Ensure arming switch is set to DISARMED position
17) (ET1 + ET2) Attach wires from the electronics box to necessary fluids systems
	1) All lines are labeled for the following connections
		1) Ensure naming tags are still connected
	2) (2X) Pressure transducers
	3) Nitrous tank load cell
	4) (3X) Servos
	5) Linear Actuator
18) (MT1 + MT2)Ensure all components on the MTS are secure 
	* If FAILED, stop the test and conduct a fix.
	* Recommended to utilize zip ties and secure loose hanging components
19) (MT1 + MT2) Ensure rope for Nitrous Suspension is secure 
	1) Use constrictor knots if needing to secure the rope to other supports
	2) Secure the rope to the tank via a carrier knot
		1) Use the following [video](2. [https://www.youtube.com/watch?v=AYtLw3S-3Wo](https://www.youtube.com/watch?v=AYtLw3S-3Wo))
	3) Tighten metal hose clamp around the tank with an appropriate screw driver (flathead).
	4) If needed, tape the rope down to the tank
	5) Once the tank has had its initial weigh make sure to connect the rope to the load cell.
20) Record the initial weight of the Nitrous tank in the Measurement sheet
	1) Measurement sheet: [TE-HX1-AER-0003](https://mavsuta-my.sharepoint.com/:w:/r/personal/niq1894_mavs_uta_edu/Documents/Aeromavs%20Hybrid/Technical%20Reports%20(TR)/Hybrid%20Experimental%201%20(HX1)/Experiment%20Reports/TR-HX1-AER-0003.docx?d=w483a116043244c3e90b92177262d07d6&csf=1&web=1&e=quSjSD)
21) (MT1) Connect Fluid Line to Nitrous Tank Port
22) (ET1) Attach battery to microcontrollers
23) (ET1) Verify communication between microcontrollers
	1) Boot Cycle (off/on)
	2) Plug in ASDR and check signals are sent
		1) Should be visually evident
		2) Check for interference
	3) Go to code
		1) Change link frequency
		2) Reflash code onto both microcontrollers
	4) Check Wiring Connections
	5) Check board health with multimeter
		1) If pin is faulty (on when intended to be off), board is dead
		2) Swap to backup board
	6) If above fails: Test ends.
24) (ET1) Attach main batteries to the system
25) (ET1) Attach DIN connector to pressure transducer
26) (ET1) Connect Pressure transducer to Arduino with DIN cap
27) (ET1) Check RF Spectrum
	1) Proceed if working band is clear
	2) If working band is NOT clear:
		1) Move to different band without existing active transmission
28) (ET1) Boot up putty on laptop
29) (ET1) Scan for unknown incoming packets
	1) Change to frequencies
30) (ET1 + MT1) Check Linear Actuator is able to move. 
	1) If NOT working, halt the test and fix it.
31) (TM) Ensure team members are no longer working on the MTS or electronic
	1) All hands must be off test equipment
	2) Make verbal statement: "HANDS OFF" 3X
32) (TM) Confirm with MT1 that system is ready to proceed
33) (TM) Confirm with ET1 that electronics are ready to proceed
34) (TM) Reduce MTS personnel to minimum required for further steps
	1) Required Personnel:
		1) Test Manager
		2) Mechanics Field Technician 1
		3) Electronics Field Technician 1
35) (TM) Communicate to all personnel that system is ARMED
36) (ET1) Switch arming switch to ARMED position
37) (ET1) Test Solenoid and verify data logging
	1) Send command to close solenoid
	2) Listen for audible Click
		1) If fails:
			1) Check voltages using voltmeter
				1) Ensure 12v wires are not touching as they will arc
			2) Check Batteries
				1) Check battery voltage using multimeter
			3) Check wiring
		2) If solenoid cannot be replaced, and is confirmed to have FAILED, test ends.
	3) Verify data has been logged to correct file
38) (ET1) Zero out pressure gauges
	1) Move range indicators to maximum and minimum of the test: Maximum pressure of 800 psi
39) (MT1) Ensure all solenoids are in the off position, ensure all valves are closed if necessary. 
40) (MT1+MT2) Open Nitrous Tank line
	1) Slowly open line.
41) (MT1) Check Nitrous Pressure
	1) If pressure is above 800 psi
		1) Close Nitrous Tank line
		2) Cool Nitrous Tank with some water and shade.
42) (TM) Clear pad of all personnel beyond safety line
43) (ET1) Issue FIRE command
44) (ALL) Wait 4 minutes
	1) Allows for nitrous to leave immediate vicinity of the MTS.
	2) Before approaching use GAS Sensors to see if gas is still there, if it is wait outside of exclusion zone.
45) (TM + ET1) If needed, use CO2 canisters and flush system of the Nitrous
46) Repeat the test for every effective area of the injector.
47) Clear the pad once all tests are completed.
	1) Remove all equipment safely and securely
	2) Clean up all trash
	3) Return all equipment to the lab in a timely manner.

### CFT.7 Emergency Procedures
If Nitrous tank pressure raises above 900 psi while personnel are behind safety line: 
1. Open Nitrous valve (solenoid) 
2. Approach Nitrous tank after several minutes 
3. Cool tank down with ice water

If any adjustments to location of test equipment must be made: 
1. Close Nitrous tank line 
2. DISARM the system by switching the arming switch to the OFF position. 
3. Unplug batteries 
4. Detach electric wires from electronics box to fluids system 
5. Denote new location and orientation of equipment and communicate to team
6. Slowly move test stand to new location and orientation 
7. Repeat Steps 20-34 in Section 6 to resume testing

Fire Issue:
1. Announce fire is occurring, shut off Nitrous remotely if possible
2. Grab fire extinguisher and smother out fire.
3. Inform proper authorities as directed by the RSO.

Personnel Injury:
1. Announce personnel injury
2. Inform RSO & Contact authorities if needed 
3. Remove person from site if possible
4. Utilize equipment from First AID kit to fix issue unless told otherwise.



### Summary and Suggestions
This is to be completed immediately after the test to help provide the analytical report some context. 