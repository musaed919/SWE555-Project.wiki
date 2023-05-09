
1 Introduction 3
1.1 Purpose . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3
1.2 Intended Audience . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3
1.3 Intended Use . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3
1.4 Product Scope . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3
1.5 Risk Definitions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
2 Overall Description 5
2.1 User Classes and Characteristics . . . . . . . . . . . . . . . . . . . . . . . 5
2.2 User Needs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5
2.3 Operating Environment . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5
2.4 Constraints . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5
2.5 Assumptions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
3 Requirements 7
3.1 Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
3.2 Non Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . 7
4 User Stories 8
2
1 Introduction
1.1 Purpose
The purpose of this IoT Farm Irrigation System is to provide an automated solution for
monitoring and controlling the water flow to crops based on their moisture levels. The
system aims to reduce water usage and optimize crop growth by ensuring that crops
are not over-watered or under-watered. The system will be developed in a simulation
environment to collect and analyze data from the system. This SRS document outlines
the requirements, functionalities, and constraints of the IoT Farm Irrigation System.
1.2 Intended Audience
The intended audience for this IoT Farm Irrigation System’s SRS includes developers,
engineers, and stakeholders involved in the development and implementation of smart
agriculture solutions. This document aims to serve as a reference for the development
team and stakeholders to ensure that the requirements and functionalities of the system
are clearly defined and understood. It also facilitates communication and collaboration
between the development team and stakeholders throughout the development process.
1.3 Intended Use
The IoT Farm Irrigation System’s SRS is intended to be used as a comprehensive guide
to develop a smart irrigation system that provides an automated solution for monitoring
and controlling the water flow to crops based on their moisture levels. The system aims
to reduce water usage and optimize crop growth by ensuring that crops are not over-
watered or under-watered. The system will collect and analyze data from the system.
The SRS is intended to provide clear guidelines for the development team to ensure that
the system meets the intended use case and is scalable, adaptable, and user-friendly.
1.4 Product Scope
The IoT Farm Irrigation System is an automated solution for monitoring and controlling
water flow to crops based on their moisture levels. The scope includes the hardware and
software components necessary for the system to function as intended. The system will
include sensors to measure soil moisture levels, a micro controller to process the sensor
data and control water flow, and a user interface to allow farmers to monitor and adjust
3
the system settings. The system will be designed to be scalable and adaptable to different
crop types and irrigation needs.
1.5 Risk Definitions
The IoT Farm Irrigation System may encounter various risks during development and
deployment that could impact its functionality, usability, and security. Risks that could
affect the system’s development include issues related to hardware and software com-
ponents, technical knowledge of the development team, and potential changes to the
development environment. Risks related to system deployment include issues related to
hardware and software compatibility, user acceptance, and potential security vulnerabili-
ties. The development team will mitigate these risks by conducting thorough testing and
quality assurance procedures throughout the development process, and implementing ap-
propriate security measures to protect the system from potential threats. Additionally,
the development team will establish contingency plans to address any unforeseen risks
that may arise during development or deployment
4
2 Overall Description
The IoT Farm Irrigation system is a comprehensive solution for monitoring and con-
trolling water flow to crops based on their moisture levels. The system aims to reduce
water usage and optimize crop growth by ensuring that crops are not over-watered or
under-watered.
2.1 User Classes and Characteristics
The users of the IoT Farm irrigation system will be agricultural workers and farmers
who are responsible for the irrigation of crops. The users will have a basic understanding
of technology and the ability to use a user-friendly interface.
2.2 User Needs
The farm operations team represented by their manager will need to monitor and control
the water flow to the crops. This is accomplished by monitoring the water tank level
and land moist level. Also, to control irrigation system sprinklers. This is to ensure
optimized water usage and crop growth.
The primary user needs are to monitor soil moisture levels, adjust water flow to crops
based on moisture levels, and view historical data on crop growth and water usage. The
system should provide real-time notifications and alerts when moisture levels fall outside
of predetermined thresholds. Additionally, the system should be scalable and adaptable
to different crop types and irrigation needs.
2.3 Operating Environment
The IoT farm irrigation system will be designed to operate in an agricultural environ-
ment, where it will be exposed to weather conditions such as rain, sun, and wind. The
system will also operate in a wireless network environment, where it will communicate
with the user interface wirelessly.
2.4 Constraints
The IoT farm irrigation system will be designed to operate within a limited power supply,
and the hardware components will be limited by cost and size. The system will also be
constrained by the operating environment, which may affect the performance of the
hardware components.
5
2.5 Assumptions
There are several factors that need to be taken into consideration for successful imple-
mentation of this system:
1. It is assumed that there is a tank in the farm.
2. It is assumed that the users of the system have a basic understanding of agricultural
practices and the importance of water management for crop growth. This will help en-
sure that the system is used correctly and effectively.
3. It is assumed that a reliable power source is available to power the system. This could
include a connection to the electrical grid or a renewable energy source.
6
3 Requirements
IoT farm irrigation system will have functional requirements and non functional :
3.1 Functional Requirements
Functional requirements which mainly describes the interactions between the irrigation
system with the environment independent of implementation details. There are several
functional requirements which are listed below:
1. System must sense the moisture level of the land.
2. System must display the moisture level in the main screen.
3. System must indicate whether the moisture level is acceptable or not acceptable using
color coding.
4. System must have internal o’clock to know the day time and to have timer.
5. System must automatically turn on/off the irrigation sprinklers based on land mois-
ture level and day time.
6. System must sense the water tank level.
7. System must display the tank level in the main screen.
8. System must indicate whether the tank level is acceptable or not acceptable using
color coding.
9. System must send a text message to the farm manager if there is no enough water in
the tank.
3.2 Non Functional Requirements
Nonfunctional requirements are user visible aspects of the system and not directly re-
lated to functional behaviour. There are several nonfunctional requirement:
1. The screen must be in a sleep mode unless a button is pressed.
2. The maximum response time of the irrigation system must be 1 minute.
3. A user must create an account and manage related data (UserID, Password, Birth
day,...).
4. Account must be locked after 5 logins.
5. System must follow International System (SI) of Units for all measurements.
6. System must support English language.
7. System time zone must be GMT+3.
7
4 User Stories
1. As a farmer, I want the irrigation system to measure the soil moisture so that I
can ensure my corps receive the appropriate amount of water.
Confirmation:
1. The soil moisture readings are reasonable and healthy: The system should
provide accurate soil moisture measurements and display them in a user interface.
2. The soil moisture readings are faulty: The system should display an error
message: ”The reading is faulty, check sensor”
3. There is a communication error where the reading can’t be collected, show error
message: ”Communication Issue”
2. As a farmer, I want to receive alerts when the water level in the tank is low, so
that I can refill it on time and avoid interruptions in irrigation.
Confirmation:
1. The tank have a low level: Send alerts to the user when the water level is low.
2. The tank level is normal: Display the reading with green color.
3. There is a communication error where the reading can’t be collected, show error
message: ”Communication Issue”
3. As a farmer, I want to monitor and control the water flow to the crops, the water
tank level, land moist level, and irrigation system sprinklers, so that I can ensure
optimized water usage and crop growth.
Confirmation:
1. Water flow automatic control: The system will automatically control the flow
based on moisture level and timer.
2. Water flow manual control: There will be option for the farmer to control the
flow and sprinklers manually.
3. Water level: The system shall display real-time water level on the user interface,
allowing the farmer to refill the tank when and as needed