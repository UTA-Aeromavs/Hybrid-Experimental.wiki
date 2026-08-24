
This document outlines general procedures for preparing Hot Fire tests for Hybrid Rocket Engines. It includes a system checklist, concept of operations (CONOPS) , and pass/fail criterions. This standard also discusses the safety considerations of each of test and assembly.

### HFT.1 Purpose of the Hot Fire Test (HFT)
The Hot Fire Test (HFT) is the culmination of the HX-1 test campaign — it validates the fully assembled hybrid motor (fuel grain, injector, igniter, and feed system) under live combustion. Where the Cold Flow Test (CFT) validates the oxidizer feed system alone, the HFT introduces the fuel grain and ignition source, converting the test from a fluids characterization exercise into a live propulsion test.

The HFT achieves several critical objectives. First, it confirms reliable ignition and sustained combustion of the fuel grain under the flow conditions characterized in cold flow. Second, it validates the internal ballistics model (chamber pressure, O/F ratio, and burn rate) against the theoretical predictions from [Internal Ballistics](https://github.com/UTA-Aeromavs/Hybrid-Experimental/wiki/Internal-Ballistics). Third, it measures actual thrust output via the load cell, allowing performance (Isp, total impulse, thrust curve) to be compared to design targets. Finally, it stress-tests the MTS structure, feed system, and instrumentation under real thermal and mechanical loads — not just the pressurized-water/inert conditions of the CFT.

Because this test introduces an ignition source and a live oxidizer/fuel reaction, the hazard profile is meaningfully higher than the CFT. Every step in this procedure assumes the CFT has already been passed on this specific feed system configuration — HFT does **not** replace or repeat oxidizer-side leak/pressure verification, it builds on it.

#### Prerequisites 
[[HTT-002 Full duration Cold Flow Test]]
[[HTT-003 Empirical Injector parametrization]]
[[HTT-106 Fuel Grain Manufacturing]]
[HTT-202 Igniter Determination](HTT-202%20Igniter%20Determination.md)
[HTT-005 Electronic Systems Check](HTT-005%20Electronic%20Systems%20Check.md)
[HTT-006 Instrumentation Calibration](HTT-006%20Instrumentation%20Calibration.md)


### HFT. 2 Personnel
The roles of the Flight Deck and personnel are not restricted to club roles. This is to ensure that all knowledgeable personnel are applied efficiently.

#### Flight Deck
While all members are outside of the exclusion zone for the test, the members of the flight deck are the only personnel operating the test equipment during the tests.

##### Test Manager
Will ensure the team follows standard, emergency, and safety procedures as setup and tests are performed. Team will progress through the test at the order/discretion of the Test Manager. Test Manager will cancel test if any Pass/Fail criterion fails or if a Standard Procedure is unable to be completed.

##### Mechanics Field Technician 1 (MT1)
Lead Mechanics Technician on site. Performs mechanical setup and monitors mechanical system during testing for failure points. Will perform on site fixes prior to any tests if safe to do so with approval from the Test Manager

##### Electronics Field Technician 1 (ET1)
Lead Electronics Technician on site. Performs electrical systems setup and monitors electrical system during testing for failure points. Will send radio command to system on-board computers to initiate and shut down tests. Will perform on site fixes prior to any tests if safe to do so with approval from Test Manager. 

==================================================================
#### Supporting Technicians
All of the members who assist in the setup, and clean up of the equipment, providing their support and expertise when needed. 

##### Mechanics Field Technician 2 (MT2)
Assists MT1 with the mechanical setup and monitoring the system during testing for failure points. Will assist in performing on sites prior to any tests if safe to do so with approval from the Test Manager.

##### Electronics Field Technician 2 (ET2)
Assists ET1 with electrical system setup and monitoring electrical system during testing for failure points. Will perform on site fixes prior to any tests if safe to do so with approval from the Test Manager.

##### Support Technicians 
Will support the other roles by filling in gaps. Helps with the movement of equipment and safety too. Consists of other members not participating in the roles listed above

### HFT.3 Required Tools
The following tools/equipment will be signed and checked off on the physical copy of the Hot Fire Testing Checklist. Items carried over from the CFT checklist are unchanged; items specific to hot fire are marked **(HF)**.

* Mobile Test Stand (MTS)
* Filled Nitrous Tank (FNT)
* FNT on MTS (with rope/carrier knot suspension + load cell + wheel)
* NEMA/ Wood box + Electronics Box
	* Attached to Nitrous Tank Holder
	* Electronics and Wiring set in box prior to test day
* Gas Panel (Regulators, gauges, manual shutoffs)
* Linear Actuator
* Test Stand/ Combustion Chamber Mount
* Nitrous Feed line system
* **(HF)** Assembled Motor: fuel grain, casing, injector, nozzle
- **(HF)** Igniter (per HTT-202 determination) + igniter leads
- **(HF)** Linear Actuator (injector/valve positioning)
- Pressure Transducers (feed line + **(HF)** chamber pressure)
- **(HF)** Thrust Load Cell (in-line with combustion chamber mount)
- Multimeter
- Gas Sensors (Honeywell, Toptes)
- Electrical Tape, Wire Stripper, Crimping Tool
- Spare power cables (power supply to microcontrollers)
- Spare Microcontroller (HELTEK ESP32)
- Solid Core Wire, Wire Cutter
- Pipe Dope, Teflon Tape (PTFE, heat-based)
- 2x Adjustable Crescent Wrench, Pipe Wrench
- Duct Tape, Paracord, Multiple Zip Ties, Clamp
- Hex Headset, Allen Key Set
- Buckets, Cold Water
- Scale for Tank
- **(HF)** Blast Shield (positioned between Flight Deck and combustion chamber)
- **(HF)** Fire Extinguisher (rated for the fuel type in use)
- **(HF)** First Aid Kit
- **(HF)** Camera if available

### HFT. 4 Design Requirements
The HFT validates the motor and MTS as an integrated system under combustion, not just the feed system in isolation.
- Reliable ignition within the expected time window (no hangfire)
- Sustained, stable combustion for the full designed burn duration
- Chamber pressure trace matches predicted internal ballistics within an acceptable margin
    - Compared against the model in [Internal Ballistics](https://github.com/UTA-Aeromavs/Hybrid-Experimental/wiki/Internal-Ballistics) and [REF 710 Internal Ballistics](https://github.com/UTA-Aeromavs/Hybrid-Experimental/wiki/REF-710-Internal-Ballistics)
- O/F ratio stays within the stable-combustion band identified from injector cold flow data (HTT-003)
- Thrust curve captured cleanly on the load cell — no signal dropout, no unexpected transients
- Structural integrity of the motor casing, mount, and MTS frame post-burn (no deformation, no loosened fasteners)
- Linear actuator holds/moves to commanded injector position throughout the burn, if throttled or multi-position
- Nozzle/throat survives without excessive erosion inconsistent with a single-use assumption
- No unexpected feed line pressure drops or backflow into the oxidizer system during combustion
- Clean, complete shutdown on command (no residual thrust, no lingering flame)

### HFT.4 Pass/Fail Criterion
- Did ignition occur within the expected window of the FIRE command? \[PASS / FAIL]
- Did the motor sustain combustion for the full designed burn duration? \[PASS / FAIL]
- Chamber pressure trace: within design margin of predicted internal ballistics? \[PASS / FAIL]
- Thrust data: clean trace captured for the full burn, no dropout? \[PASS / FAIL]
- Post-burn structural inspection: no deformation of chamber, mount, or MTS frame? \[PASS / FAIL]
- Post-burn feed system inspection: no leaks, no damage to lines or fittings? \[PASS / FAIL]
- Linear actuator: responded correctly to all commanded positions during the burn? \[PASS / FAIL]
- Electronics Validation
    - Signal Acknowledgement Packets
    - Data Collection (pressure, thrust, temperature channels all logging)
    - Automated Testing regime — are all systems functional?
        - Servos
        - Solenoid
        - **(HF)** Igniter continuity check
    - Chamber Pressure Transducer Calibrated and zeroed prior to test \[Pass/Fail]
    - Load Cell tared and calibrated prior to test \[Pass/Fail]
- Materials Packed?
    - Check the Material Packing SOP: \[PASS / FAIL]
- RSO Approval \[Pass / Fail]
- N2O Acquisition prior to test day \[Pass / Fail]
- **(HF)** Fuel grain inspection (no cracks, correct dimensions, correct mass recorded) \[Pass / Fail]
- **(HF)** Igniter installed and continuity-checked, leads clear of any pinch points \[Pass / Fail]
- Mechanics
    - Can the system hold operating pressure? \[PASS / FAIL]
    - Is the MTS secure? \[PASS / FAIL]
    - Are all components on the MTS secure and immovable for the testing phase? \[PASS / FAIL]
    - **(HF)** Is the Blast Shield correctly positioned? \[PASS / FAIL]

### CONOPS
Beginning of the Standard Procedure 
1. (TM) Check in with the RSO and communicate the HFT plan
2. (TM) Work with RSO to determine appropriate test stand location, considering the same siting factors as CFT plus an extended safety line for combustion (see HFT.5 exclusion zone note below)
3. (TM) Denote Safety Line for test site and communicate marking to team members — combustion tests require a larger exclusion radius than cold flow; confirm the specific distance with the RSO before proceeding
4. (TM + SP) Ensure pre-determined people have Gas Sensors and are functioning (TOPTES and Honeywell)
5. (ALL) Perform Foreign Object Debris (FOD) walk around test area and transport path, same as CFT.6 step 5
6. (MT1 + MT2) Inspect fuel grain: check for cracks, correct dimensions, record grain mass
7. If FAILED, do not proceed — replace or reject grain per Material Packing SOP
8. (MT1 + MT2) Install fuel grain and assemble motor casing onto the combustion chamber mount
9. (MT1 + MT2) Install and torque nozzle
10. (ET1) Install igniter per HTT-202 and route leads clear of any moving parts or pinch points
11. (ET1) Perform igniter continuity check
	- If FAILED, replace igniter and re-check before proceeding
12. (ET1) Ensure backup laptop has required programs prior to test
13. (ET1) Confirm primary laptop used to send commands is charged and working
	- If NOT working: switch to backup laptop and reconfirm
14. (ET1 + MT1) Ensure the Linear Actuator is functioning
	- If FAILED, stop the test and conduct a fix
15. (ET1 + MT1) Ensure the solenoids and actuators for both main and dump line are functioning
	- If FAILED, stop the test and conduct a fix
16. (MT1 + MT2) Ensure the Nitrous Tank is secure to the weight system
	- If FAILED, stop the test and conduct a fix
17. (ET1) Ensure data measurements from the Weight (load cell) and Chamber Pressure systems are read and accurate
	- If FAILED, stop the test and conduct a fix
18. (MT1 + MT2) Ensure all feed lines are secure and NOT leaking
	- If FAILED, stop the test and conduct a fix
19. (TM + ET1) Ensure arming switch is set to DISARMED position
20. (ET1 + ET2) Attach wires from the electronics box to necessary systems
21. All lines are labeled for the following connections
22. Pressure transducers (feed line + chamber)
23. Nitrous tank load cell
24. Thrust load cell
25. Servos
26. Linear Actuator
27. Igniter leads
28. (MT1 + MT2) Ensure all components on the MTS are secure — zip-tie or otherwise fix any loose hanging components
29. (MT1 + MT2) Ensure rope for Nitrous Suspension is secure (per CFT.6 steps 16.1–16.5)
30. Record the initial weight of the Nitrous tank and the tared thrust load cell reading in the Measurement sheet
31. (MT1) Connect Fluid Line to Nitrous Tank Port
32. (ET1) Attach battery to microcontrollers
33. (ET1) Verify communication between microcontrollers (boot cycle, ASDR check, frequency check, wiring/board health check, backup board swap if needed)
	- If verification fails: Test ends
34. (ET1) Attach main batteries to the system
35. (ET1) Attach DIN connector to pressure transducers (feed + chamber)
36. (ET1) Check RF Spectrum — proceed only if working band is clear, otherwise move to a clear band
37. (ET1) Boot up putty on laptop and scan for unknown incoming packets
38. (ET1 + MT1) Check Linear Actuator is able to move
	- If NOT working, halt the test and fix it
39. (TM) Position the Blast Shield between the Flight Deck position and the combustion chamber
40. (TM) Ensure team members are no longer working on the MTS or electronics
41. All hands must be off test equipment
42. Make verbal statement: "HANDS OFF" 3X
43. (TM) Confirm with MT1 that system is ready to proceed
44. (TM) Confirm with ET1 that electronics are ready to proceed
45. (TM) Reduce MTS personnel to minimum required for further steps (Test Manager, MT1, ET1)
46. (TM) Communicate to all personnel that system is ARMED
47. (ET1) Switch arming switch to ARMED position
48. (ET1) Test Solenoid and verify data logging (per CFT.6 step 34)
49. (ET1) Zero out pressure gauges and confirm chamber pressure transducer and thrust load cell are reading zero/baseline
50. (MT1) Open Nitrous Tank line
51. (MT1) Check Nitrous Pressure — if above spec, close line and cool tank with water/shade
52. (TM) Clear pad of all personnel beyond safety line
53. (TM) Verbally confirm RSO clearance to proceed with ignition
54. (ET1) Issue IGNITION command
55. (ALL) Observe motor for ignition confirmation (chamber pressure rise + visual/audible confirmation if safe to observe from behind the line)
	- If no ignition confirmed within the expected window: declare HANGFIRE and proceed to HFT.7
56. (ALL) Monitor burn for full designed duration; TM may call an abort per HFT.7 if any off-nominal condition is observed
57. (ET1) Issue SHUTDOWN / SAFE command at completion of designed burn duration
	1. (ALL) Wait a minimum of 4 minutes before approaching, using Gas Sensors to confirm the area is clear
	- If gas is still detected using the GAS Sensors, wait outside the exclusion zone until clear
58. (TM + ET1) If needed, use CO2 canisters to flush any residual nitrous from the system
59. (MT1 + MT2) Post-burn inspection: motor casing, nozzle, chamber mount, MTS frame, and feed lines for damage or deformation
60. Clear the pad once all tests and inspections are completed
61. Remove all equipment safely and securely
62. Clean up all trash
63. Return all equipment to the lab in a timely manner

### HFT. 7 Emergency Procedures


##### HANGFIRE (no confirmed fire after FIRE command)
1. TM declares HANGFIRE immediately and communicates it to all personnel
2. Do NOT approach the motor - maintain the safety line for the mandatory wait period
3. (ET1) Issue Safe/SHUTDOWN command and close the oxidizer line remotely if possible
4. After mandatory wait period has elapsed, TM + RSO determine safe approach to - approach procedure
5. (MT1 + ET1) Approach only with TM and RSO approval, verify system is fully safe (oxidizer line closed, igniter circuit isolated) before handling the motor.

#### Chamber Over-pressure or Structural Anomaly during burn:
1. (ET1) Issue immediate SHUTDOWN/SAFE Command
2. (TM) Clear ALL personnel further back
3. Follow the post-shutdown wait and gas-clearing procedure (HFT.6 Steps 49-59) before any approach

#### Nitrous tank over-pressurizing 
- Open Nitrous valve (solenoid)
- Approach Nitrous tank after several minutes
- Cool tank down with ice water

#### If Any Adjustments need to be made
- Close Nitrous tank line
- DISARM the system by switching the arming switch to the OFF position
- Unplug batteries
- Detach electric wires from electronics box to fluid system and instrumentation
- Denote new location and orientation of equipment and communicate to team
- Slowly move test stand to new location and orientation
- Repeat Steps 25–39 in HFT.6 to resume testing

### Summary and Suggestions:
This is to be completed immediately after the test to help provide the analytical report some context. 