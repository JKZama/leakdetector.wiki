# Localized Leak Detector
This project is for the 4096/4097 CpE/EE courses at Missouri University of Science & Technology. All libraries used are under an LGPL or less restrictive license.

_by Jesse Zamazanuk, Aaron Harmon, Julia White, Cory Moore_

## Brief
Main node software is designed to be tested and run on a Raspberry Pi 3 Model B. Sensor node sofware is designed to be tested and run on an Arduino Uno R3 Sensors used on each node: DHT-22 and analog water level sensor

Software should work with any UART compatible physical layer. We used MAX485 chips with receiver and driver pins connected to serial TX/RX on all sensor nodes. DriverEnable/ ReceiverEnable-Complement pins were tied together and connected to D2 pin on sensor nodes. A generic USB to RS-485 converter was used on the host node which is recognized as "ch341-uart" by the Pi.

### Table of Contents

**Introduction**
	
Executive Summary
	
Background and Problem Statement
	
* Existing Works
	
* Global and Societal Context and Motivation
	
**Design and Methods**
	
Goal 1:  Develop an Initial Conceptual Design
	
Goal 2: Buy and Test Hardware
	
Goal 3: Write Software	

Goal 4: Test the Final Design	

Deliverable(s)	

Specifications and Requirements	

**Technical Approach and Results**	

Final Design	

Results	

**Management**	

Project Milestones	

Encountered Challenges and Lessons Learned	

Team Ethics Discussion	

Budget	

Funding Source	

Human Safety Assessment	

Member Credentials and Responsibilities	

Teamwork	

Jesse Zamazanuk (jkzq62@mst.edu, CpE major)	

Aaron Harmon (afhpq4@mst.edu, CpE major)	

Cory Moore (cdmz46@mst.edu, EE & CpE major)	

Julia White (jwk8f@mst.edu, EE major)	

**Conclusions and Future Work**	

Conclusions and Lessons Learned	

Suggested Improvements	

References	