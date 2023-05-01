# 1.	Introduction
## 1.1	Purpose
The purpose of this Software Requirements Specification (SRS) is to define the requirements for the Amtrak Ticket Booking System (ATBS). This document will outline the features, functionalities, and constraints of the system to ensure a seamless ticket booking experience for Amtrak passengers, as well as providing a clear guideline for developers during the software development process.
## 1.2 Scope	
a) The software product to be produced is the Amtrak Ticket Booking System (ATBS).

b) The ATBS will allow passengers to search for available trains, view schedules, book tickets, manage their reservations, and request refunds. The system will also handle seat selection, ticket pricing, and payment processing.

c) The application of the ATBS aims to improve customer satisfaction by providing an easy-to-use, efficient, and secure platform for passengers to book and manage their train travel. The system will help Amtrak streamline their operations, reduce errors, and increase revenue by enhancing the overall ticket booking experience.

d) This SRS is consistent with higher-level specifications and outlines the detailed requirements for the ATBS
## 1.3 Product Overview
### 1.3.1 Product perspective
The ATBS is a part of the larger Amtrak train management system. It interfaces with other subsystems, such as the train scheduling system, seat management system, and payment processing system. The ATBS will provide an intuitive user interface for passengers and will communicate with the mentioned subsystems to ensure accurate and up-to-date information.

### 1.3.2 Product functions
The major functions that the ATBS will perform include:
a) Search for trains: Allow passengers to search for available trains based on their travel preferences, such as origin, destination, date, and time.

b) View schedules: Display train schedules, including departure and arrival times, durations, and layovers, if applicable.

c) Book tickets: Enable passengers to book tickets by selecting their desired train, class, and seat.

d) Manage reservations: Provide passengers with the ability to view, modify, or cancel their reservations.

e) Request refunds: Allow passengers to request refunds for eligible reservations.

f) Seat selection: Offer an interactive seat map for passengers to choose their preferred seats.

g) Ticket pricing: Calculate and display the total price of a ticket, including applicable discounts and fees.

h) Payment processing: Integrate with a secure payment gateway to process payments and issue tickets.

### 1.3.3 User characteristics
The intended users of the Amtrak Ticket Booking System (ATBS) include a wide range of passengers, such as:
a) Frequent travelers: Individuals who travel regularly for business or personal reasons and are familiar with booking systems.

b) Occasional travelers: People who travel infrequently and may have limited experience with booking systems.

c) Elderly users: Senior citizens who might have limited technical expertise and may require a more intuitive and easier-to-use interface.

d) Users with disabilities: Individuals with visual, auditory, or physical impairments who may require specific accessibility features to interact with the system.

e) International users: Passengers from different cultural and linguistic backgrounds who may require multi-language support.

### 1.3.4 Limitations
The following limitations will impact the development and implementation of the ATBS:
a) Regulatory policies: Compliance with relevant transportation regulations and data protection laws.

b) Hardware limitations: Ensuring compatibility with various devices and screen sizes, including desktops, laptops, tablets, and smartphones.

c) Interfaces to other applications: Seamless integration with other subsystems, such as train scheduling, seat management, and payment processing systems.

d) Parallel operation: Enabling multiple users to access and use the system concurrently without performance degradation.

e) Audit functions: Implementing features to track and log user activities for security and auditing purposes.

f) Control functions: Ensuring proper access control and authorization mechanisms are in place.

g) Higher-order language requirements: Utilizing modern programming languages and frameworks to ensure maintainability and scalability.

h) Signal handshake protocols: Ensuring reliable and secure communication between the ATBS and its interfacing subsystems.

i) Quality requirements: Meeting performance, reliability, and usability standards.

j) Criticality of the application: Ensuring high availability and fault tolerance, as the system is essential for Amtrak's operations.

k) Safety and security considerations: Implementing robust security measures to protect user data and prevent unauthorized access.

l) Physical/mental considerations: Designing an intuitive and user-friendly interface that caters to users with varying levels of technical expertise and physical abilities.	

## 1.4 Definitions
Amtrak RideReserveSM: A type of reservation that can be made by multi-ride customers on Amtrak.com and on the Amtrak app. RideReserve reservations applies to all multi-ride ticket holder reservations (existing and new bookings), for Amtrak travel.

CSQS: Customer Service Quality Supervisor.

EIC: Employee in Charge

eMD: (eTicketing Mobile Device) An electronic device (Smartphone) used for lifting tickets electronically and assist with other train related tasks.

LSA: Lead Service Attendant - is responsible for the operation of Food Service Cars. The title of Steward and Employee-in-Charge (EIC) have been classified as LSA to reflect common usage

OSHA: Occupational Safety & Health Administration - an agency of the United States Department of Labor created by Congress. Its mission is to prevent work-related injuries, illnesses, and deaths by issuing and enforcing rules (called standards) for workplace safety and health

OSA: Operations Service Advisory – an Amtrak document used to inform Train Service, Onboard Service and Station Service Employees of job related information that has a defined time limit and does not permanently change any policies or procedures in the Service Standards: Manual for Train Service and Onboard Service Employee

TA: Train Attendant - assists passengers in either Coach or Sleeping Cars

TSA: Transportation Security Administration - is a component of the Department of Homeland Security and is responsible for security of the nation’s transportation systems


	
