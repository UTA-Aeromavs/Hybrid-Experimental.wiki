Requires
[[HTT-005 Electronic Systems Check]]
[[HTT-006 Instrumentation Calibration]]
[[HTT-104 Test stand integration]]
[HTT-008 Leaky Soap Test](HTT-008%20Leaky%20Soap%20Test.md)
[HTT-009 Cleaning Standard](HTT-009%20Cleaning%20Standard.md)


## Hydrostatic Test & Procedure

### HST.1 Purpose of the Hydrostatic Test
The Hydrostatic Test (HST) validates the structural integrity and leak-tightness of the fuel system before pressurized flow testing. By using water as a non-hazardous test medium, the test safely exposes design and manufacturing flaws without the risks associated with combustible propellants – allowing engineers to identify and correct problems cost-effectively before critical testing phases.   

Prior to the test, the entire system will be cleaned thoroughly to avoid contamination from machining and external debris. The cleaning will utilize industrial cleaners, water, isopropyl alcohol, and the ultrasonic cleaner. Once everything has been cleaned, the team will assemble the system.  With the system assembled, the system stressed under a leaky soap test to find weak points and fix it prior to pressurization. 

The HST achieves several critical objectives. First, it verifies that all welded joints, threaded connections, and component interfaces are properly sealed and can withstand operational pressures. Second, it confirms that the system maintains pressure without leaks across the entire assembly and all connection points. Third, it identifies manufacturing defects such as pinholes, cracks, improper welds, and assembly errors that could compromise system safety. Finally, it validates that no backflow occurs through one-way valves or check valves. During the test, the HST establishes baseline pressure-holding capability and provides a final validation of system integrity.

This HST test procedure document also contains the key to the flow of the system. Please make sure to refer to it if and when there is a failure of it is a part of the test. 

## Pre-move Procedure 
These are tests to be done prior to leaving the lab. This is to ensure all systems are ready to function for the Hydrostatic test. 

(add a section to ensure all manifolds are color-coded to identify proper manifold sections.)

### Electronics Testing
1. Test if the power supply functions.
	1. Use the multimeter to check if the battery output is within range (Find range from Nick & Ali).
2. Continuity testing to check if everything is wired corrected. 
3. Check if microcontrollers are functioning
4. Check if software is installed & working on main and redundant computers (Nick and Ali)
	1. Putty

### Packing
Ensure all the lists are packed and secured in required boxes or on the trailer/test stand. Tool & Safety must go in separate boxes. 
* If there are multiple boxes (i.e. multiple tool boxes or multiple safety boxes) number boxes and put the number next to the item.

Require another person to verify everything is packed. (PM)

### HST. 2 Required Tools & Components
The following tools will be signed and checked off on the physical copy of the Hydrostatic  Testing Checklist.

#### Safety & PPE
- Gas Sensors (REQUIRED)
	- Honeywell Sensor
	- Toptes Sensor
- Nitrile Gloves
- Safety glasses.
- First AID Kit
- Fire extinguisher(s)

#### Structural
* Trailer
* NEMA/ Wood box + Electronics Box
	* Attached to Nitrous Tank Holder
	* Electronics and Wiring set in box prior to test day
	* Installed to the test stand.
* Test Stand 
- Nitrous Feed Line System 
- Pressure Transducers 
- CO2 Canisters
- OnBoard Microcontrollers
- Motor to pump water (yet to determine)
- Buckets 
- Cold Water 
- Linear Actuator <- replacement
- Combustion Chamber
- Actuators
- Load sensor

#### Tools
- Multimeter 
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
- Flashlight


### HST.3 Design Requirements Assessed
1. The system has to hold at least 1000 psi and allow proper fluid flow 
	1. without leaks and chokes.  
2. The cutoff valves need to function properly.
	1. Cutoff valves need to close at both operating pressure and 1000 PSI.
3. Calibrate Pressure Transducer.
	1. Certain data points
	2. Certain resolution to the data points. (discuss w/ N & A)


### HST.4 Pass/Fail Criterion
1. Summary of the [HTT-008 Leaky Soap Test](HTT-008%20Leaky%20Soap%20Test.md) : 
	* What is the Leaky Soap Test? The leaky soap test allows the team to test leaks with out harmful chemicals. In this case, the team utilizes diluted dish/hand soap, which is then pumped into the system too look for clogs and leaks. This allows the team make fixes prior to pressurization with water to 1000 psi, inhibiting any failures to pass on to the next phase. 
	* Summary: 
2. Materials Packed \[Pass/Fail]
3. RSO Approval \[Pass / Fail ]
4. Electronics validation [HTT-005 Electronic Systems Check](HTT-005%20Electronic%20Systems%20Check.md) \[Pass / Fail]
	* (ask N & A)
	* Comms check
	* Packets moving
5. Instrumentation Calibration
6. Mechanics
	* Can the system hold 1000 psi? \[PASS / FAIL]
	* Is the MTS secure? \[PASS / FAIL]
	* Are all components on the MTS Secure and immovable for the testing phase? \[PASS / FAIL]
7. Are there pressure leaks? 
	1. True / False 
	2. If it does leak, can the leaks be fixed? 
		1. True / False
8. Is the Linear actuator able to move to set positions?
9. Pressure and Temperature monitoring \[PASS / FAIL]
10. Are all components properly cleaned? \[PASS/FAIL]

### HST.5 Flight Deck & Required Personnel
The roles of the Flight Deck and personnel are not restricted to organizational roles. This is to ensure that all knowledgeable personnel are applied efficiently.

#### Flight Deck
While all members are outside of the exclusion zone for the test, the members of the flight deck are the only personnel operating the test equipment during the tests.

##### Test Manager (TM)
Will ensure the team follows standard, emergency, and safety procedures as setup and tests are performed. Team will progress through the test at the order/discretion of the Test Manager. Test Manager will cancel test if any Pass/Fail criterion fails or if a Standard Procedure is unable to be completed.

##### Mechanics Field Technician 1 (MT1)
Lead Mechanics Technician on site. Performs mechanical Setup and monitors mechanical system during testing for failure points. Will perform on site fixes prior to any tests if safe to do so with approval from the Test Manager

##### Mechanics Field Technician 2 (MT2)
Assists & follows directions from MT1 with the mechanical setup and monitoring the system during testing for failure points. Will assist in performing on sites prior to any tests if safe to do so with approval from the Test Manager. 

##### Electronics Field Technician 1 (ET1)
Lead Electronics Technician on site. Performs electrical systems setup and monitors electrical system during testing for failure points. Will send radio command to system on-board computers to initiate and shut down tests. Will perform on site fixes prior to any tests if safe to do so with approval from Test Manager. 

==================================================================

#### Supporting Technicians: Non-flight deck Personnel
All of the members who assist in the setup, and clean up of the equipment, providing their support and expertise when needed. 

##### Electronics Field Technician 2 (ET2)
Assists ET 1 with electrical system setup and monitoring electrical system during testing for failure points. Will perform on site fixes prior to any tests if safe to do so with approval from the Test Manager.

##### Support Technicians
Will support the other roles by filling in gaps. Helps with the movement of equipment and safety too. Consists of other members not participating in the roles listed above.

### HST.6 Standard Procedure
Personnel responsible for each step is denoted in parenthesis next to the checkbox. 

1. IF all team members are required, step will denote (ALL).
2. IF multiple personnel are required, step will denote (+) between roles
3. If step does not require a specific person, such as transporting equipment to the MTS, step will denote (# Other).

#### Systems & Pump Check
1. (TM) Check in with the RSO and communicate the HST plan
2. (TM) Work with RSO to determine appropriate test stand location
	1. Test location should consider:
		1. Distance from possible safety lines
		2. Wind direction and speed 
		3. Orientation test stand is placed 
3. (TM) Stand-off distance
4.  Collect water into a reservoir. (Specify amount)
5. (TM + MT1 + MT2) Secure the trailer to ground.
	1. Stakes (define method)
6. (ET1) Verify wiring did not come loose in the move.
7. (ET1) Connect to microcontroller (Note which one)
	1. Send test command to verify connection is established.
8. (ET1) Test if Solenoids open & close.
	1. Must be audible click.
9. (MT1) Ensure pump valve is physically closed.
10. (MT1) Connect pump to water line and reservoir.
	1. Ensure high-pressure hose is connected to the pump securely. 
11. (MT1) Connect water pump to the system.
12. (MT1) Make verbal command: "PUMP OPEN".
13. (MT1) Turn on pump.
14. (TM + MT1) Check pressure gauge - ensure reading zero.
15. (MT1) Open Pump valve - relive pump of fluid into the system.
	1. Ensure the bleed valve is open.
	2. Ensure the solenoid is open.
16. (MT1) Ensure bleed valve has consistent fluid coming out.
	1. If successful close bleed valve.
17. (TM) Declare systems check successful if no issues, otherwise note issues down.

Image 1: Pump diagram
![pumpdiagram](doc_assets/pumpdiagram.png)

#### Standard Procedure
Start the Hydrostatic test. Note, if there is an emergency at any point during the standard procedure degrade to the Emergency procedures and follow the necessary steps to get back on track. 
(add respective diagrams.)

##### Route A
Test the main line: Tank to Manifold A to Primary Valve to Manifold C.
Look to Image 1 for visuals on the flow.

1. Ensure all valves of Manifold B are closed so no water can enter that line. 
2. Ensure all valves of Manifold A are OPEN so water can flow. 
	1. (MT1 + ET1) Note: Pump increments of 50-100 psi. 
		1. Hold at each increment. Record the pressure and voltage values 
		2. Must do until 1000 psi.
		3. Look to Step 9 of the standard procedure for analysis of the information. 
3. (MT1) Continuously pump until 800 psi reached.
4. (MT1) Pump to hold at 800 psi.
5. (MT1 + ST) Check for leaks at all connections and ports.
	1.  when at stand off distance, use phone camera to scan for leaks and cracks.
	2. If there are leaks & cracks, note the location on the diagram, stop the test & commit a repair.
6. (MT1) Increase pressure until 1000 psi reached.
7. (MT1) Pump to hold at 1000 psi.
8. (MT1 + ST) Check for leaks at all connections and ports. 
9. (MT1 + ST) Open bleed valve away from electronics and people.

10. (ET1) Pressure Transducer calibration: Note this is completed during the hydrostat. 
	1. Using the hydrostatic test, hold to various test pressure leading up to 800 psi and 1000 psi. 
		1. Each pump should increase between 50-100 psi.
		2. Record the various pressures down, and respective voltage values.
		3. Plot in excel, to create function of 1st order (linear) - ideally what fits the function best
		4. Take reading in the cold-flows too.
		5. \[PASS / FAIL]

11. (MT1 + ET1) Drying the system:
	1. Use inert gas (e.g CO2) to dry out the test system.
	2. If no inter gas is available, use the N2O during the cold-flow test to dry out the system.
	3. Wait 10 minutes for CO2 to clear area before approaching system (currently arbitrary time, looking to safety rules from EH&S).
12. Ensure all water is out of the system.

NOTE: The water tank and pump don't need to be moved, only the valves need to be closed or open depending on the test route. 

##### Route B
Test the redundant line: Tank to Manifold B to Primary Valve to Manifold C.
Look to Image 1 for visuals on the flow.

12. Ensure all valves of Manifold A are closed so no water can enter that line. 
13. Ensure all valves of Manifold B are OPEN so water can flow. 
	1. (MT1 + ET1) Note: Pump increments of 50-100 psi. 
		1. Hold at each increment. Record the pressure and voltage values 
		2. Must do until 1000 psi.
		3. Look to Step 9 of the standard procedure for analysis of the information. 
14. (MT1) Continuously pump until 800 psi reached.
15. (MT1) Pump to hold at 800 psi.
16. (MT1 + ST) Check for leaks at all connections and ports.
	1.  when at stand off distance, use phone camera to scan for leaks and cracks.
	2. If there are leaks & cracks, note the location on the diagram, stp the test & commit a repair.
17. (MT1) Increase pressure until 1000 psi reached.
18. (MT1) Pump to hold at 1000 psi.
19. (MT1 + ST) Check for leaks at all connections and ports. 
20. (MT1 + ST) Open bleed valve away from electronics and people.

21. (ET1) Pressure Transducer calibration: Note this is completed during the hydrostat. 
	1. Using the hydrostatic test, hold to various test pressure leading up to 800 psi and 1000 psi. 
		1. Each pump should increase between 50-100 psi.
		2. Record the various pressures down, and respective voltage values.
		3. Plot in excel, to create function of 1st order (linear) - ideally what fits the function best
		4. Take reading in the cold-flows too.
		5. \[PASS / FAIL]

22. (MT1 + ET1) Drying the system:
	1. Use inert gas (e.g. N2) to dry out the test system.
	2. If no inter gas is available, use the N2O during the cold-flow test to dry out the system.
	3. Wait 10 minutes for N2 to clear area before approaching system (currently arbitrary time, looking to safety rules from EH&S).
23. Ensure all water is out of the system.

24. Prep for the Cold Flow Test (CFT) IFF there are no leaks through the system.
25. (MT1 + ST) Disconnect the water line from the pump
26. (MT1 + ST) Disconnect the pump from the system.
27. (MT1 + ST) Electronics can stay connected - unless repairs need to be made.
28. If there are any fires or personnel injuries default to the emergency procedures for the required issue. 
29. (MT1 + ST) Begin preparations for the Cold Flow Test 


#### Emergency Procedures

##### Leaks Issue:
1. If there are fluid leaks present and noticed at any point in the system - initiate shut down. Look to the shutdown procedure for adjustments below.
	1. For shutdown, close shut-off pumps to section off the leak.
	2. Isolate the leak
2. Once the leak has been isolated
	1. Clear the system of water
	2. Either:
		1. Add pipe dope to the leaking joint
		2. Tighten the joint.
3. Repeat the process for all leaks.
4. Once leaks have been cleared, return to step 1 of the Standard Procedure of that Route. 

##### Fire Issue:
1. Announce fire is occurring, shut off water remotely if possible.
2. Move personnel to a safe distance.
3. If possible grab fire extinguisher and smother out fire.
4. Inform proper authorities as directed by the RSO Immediately.

##### Personnel Injury:
1. Test manager announce personnel injury
2. Inform RSO & Contact authorities if needed 
3. Remove person from site if possible
4. Utilize equipment from First AID kit to fix issue unless told otherwise.
 
##### Shutdown to make adjustments: 
- Close Nitrous tank line
- DISARM the system by switching the arming switch to the OFF position
- Unplug batteries
- Detach electric wires from electronics box to fluid system and instrumentation
- Denote new location and orientation of equipment and communicate to team
- Slowly move test stand to new location and orientation
- Repeat Steps 25–39 in HFT.6 to resume testing

### Summary & Suggestions
Filled out during test.