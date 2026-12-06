# User Requirements Specification (URS)
**Status:** Draft
**Version:** 0.3

## 1. Purpose
The purpose of this document is to define the user requirements for the developments
of an automated liquid filling system.

## 2. Intended Use
The system is inteded to automatically dispense a predefined quantity of water into a container,
verify the dispensed quantity against established acceptance criteria
and record filling results for traceability. 

## 3. Scope
The system includes container detection, weight measurement, automated liquid dispensing,
filling verification, operator interaction and electronic recording of filling results.

## 4. Functional Requirements
|ID                              |                         User Requirement|
|--|--|
|URS-001                          |                        The system shall automatically detect a bottle placed underneath the dispensing nozzle.|
|URS-002                          |                        The system shall measurse and record the weight of the empty bottle before dispensing.|
|URS-003                          |                        The system shall dispense a specified target quantity of liquid.|
|URS-004                          |                        The system shall automatically stop dispensing when the target quantity is reached.|
|URS-005                          |                        The system shall measure and verify the final dispensed quantity.|
|URS-006                          |                        The system shall display PASS or FAIL based on predefined acceptance criteria.|
|URS-007                          |                        The system shall store filling results for traceability.|

## 5. Safety, Fault Handling and Recovery Requirements 
|ID                              |                         User Requirement|
|--|--|
|URS-008                          |                        The system shaall prevent pump activation and display an error message if no bottle is detected when the operator initiates a filling cycle.
|URS-009                          |                        The system shall deactivate the pump within one second of detecting bottle removal during dispensing, display an error message and record the interrupted cycle.
|URS-010                          |                        The system shall classify and record filling results outside the predefined acceptance range as FAIL and notify the operator.
|URS-011                          |                        The system shall deactivate the pump and display an error message if the measure weight does not increase sufficiently within a predefined monitoring period during dispensing.
|URS-012                          |                        The system shall deactivate the pump and display an error message if invalid or missing weight measurements are detected during dispensing.
|URS-013                          |                        The system shall retain a persistent record identifying any filling cycle interrupted by a power failure.
|URS-014                          |                        Following power restoration, the system shall keep the pump inactiva and require operator intervention before initiating another filling cycle.
|URS-015                          |                        The system shall display an error message if a filling results cannot be saved sucessfully.
|URS-016                          |                        The system shall retain unsaved filling record in persistent storage for subsequent recovery, where storage remains available,
|URS-017                          |                        The system shall prevent initiation of a new filling cycle while a previous filling record remains unsolved.
|URS-018                          |                        The system shall require operator acknowledgement and resolution of active faults before permitting a new filling cycle. 
|URS-032                          |                         The system shall automatically stop dispensing if the maximum permitted dispensing time is exceeded.


## 6. Performance Requirements
|ID                              |                         User Requirement|
|--|--|
URS-019                          |                       The system shall have an initial target filling volume of 100 mL of water.
URS-020                          |                       The system shall classify a dispensed volume between 98 and 102 mL, inclusive, as meeting the volume acceptance criteria.
URS-021                          |                       The system shall complete a normal dispensing operation wihin 30 seconds. beginning when water enters the bottle and when it stops. 

## 7. Data and Traceability Requirements
|ID                              |                         User Requirement|
|--|--|
URS-022                          |                       Each filling cycle shall be assigned a unique identifier before dispensing begins.
URS-023                          |                       Each filling record shall include a timestamp, target volume, initial bottle weight, final bottle weight, calculated dispensed volume and cycle status, where available.
URS-024                          |                       The system shall retain records of successful, failed and interrupted filling cycles.
URS-025                          |                       The system shall prevent duplicate filling records during recovery or retry operations.


## 8. Operational Requirements
|ID                              |                         User Requirement|
|--|--|
URS-026	                         |                       The operator shall be able to manually initiate a filling cycle.
URS-027	                         |                       The operator shall be able to manually stop an active filling cycle.
URS-028	                         |                       The system shall display its current operational status.
URS-029                          |                       The operator shall be able to view previous filling results.
URS-030	                         |                       The system shall support calibration of the weight measurement system.
URS-031	                         |                       The system shall prevent repeated filling of the same bottle without a new operator initiation and bottle removal.



## 9. Revision History
|Version	|Date	|Author	|Description of changes|
|--|--|--|--|
|0.1	|2026-12-07|	Me	|Initial draft of the URS.|
|0.2|	2026-12-07|	Me	  |Corrected requirement IDs, improved formatting, clarified dispensing time and added operational requirements.
|0.3| 2026-12-07|  Me|  Updated formatting and corrected requirement IDs in the User Requirements Specification document. Added a new requirement for maximum dispensing time.
|0.4| 2026-12-07| Me | Added requirement URS-032 for automatic dispensing stop based on time.
