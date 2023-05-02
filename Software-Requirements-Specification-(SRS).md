# 1.	Introduction
## 1.1	Purpose
The purpose of this Software Requirements Specification (SRS) is to define the requirements for the Amtrak Ticket Booking System (ATBS). This document will outline the features, functionalities, and constraints of the system to ensure a seamless ticket booking experience with the addition of a seat selection for Amtrak passengers, as well as providing a clear guideline for developers during the software development process.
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

# 2. References
https://www.amtrak.com/content/dam/projects/dotcom/english/public/documents/corporate/foia/amtrak-service-standards-manual-091321-redacted.pdf
# 3. Requirements 
The Amtrak Ticket Booking System (ATBS) software requirements are specified in detail to allow designers and testers to ensure the system satisfies these requirements.
Functional Requirements:

Functional Requirements:

FR-1: The system should allow users to search for train schedules 

FR-2: The system should allow users to book a train ticket
 
FR-3: The system should allow users to select preferred seats 

FR-4: The system should allow users to apply discounts and promotions 

FR-5: The system should calculate and display the total fare 

FR-6: The system should process payments 

FR-7: The system should issue a digital ticket 

FR-8: The system should send a confirmation email 

FR-9: The system should allow users to cancel a ticket 

FR-10: The system should process refunds 

FR-11: The system should update seat availability after booking/cancellation 

FR-12: The system should allow users to view booking history 

FR-13: The system should allow users to create and manage user accounts 

FR-14: The system should allow customer support staff to manage inquiries 

FR-15: The system should generate management reports 

Non-Functional Requirements:

NFR-1: The system should have a fast response time for search and booking operations 

NFR-2: The system should be available and reliable 

NFR-3: The system should be scalable to handle a large number of users 

NFR-4: The system should have a user-friendly interface 

NFR-5: The system should ensure data security and privacy  

## 3.1 Functions
The fundamental actions of the ATBS include:

a) Validity checks on the inputs: The system should verify the user input, such as travel dates, passenger details, and payment information.

b) Exact sequence of operations: The system should follow a specific sequence of operations, from selecting the desired train route and seat to processing payment and issuing the ticket.

c) Responses to abnormal situations, including:

Overflow: The system should handle high traffic loads during peak hours and maintain its performance.

Communication facilities: The system should maintain stable communication with other subsystems, such as train scheduling and payment processing systems.

Error handling and recovery: The system should detect and handle errors, informing users and providing recovery options when possible.

d) Effect of parameters: The system should adapt its behavior based on user input, such as seat preferences, travel class, and fare type.

e) Relationship of outputs to inputs, including:

Input/output sequences: The system should display search results based on user input, and the ticket booking process should follow a logical sequence.

Formulas for input to output conversion: The system should calculate the total fare based on the chosen route, travel class, and any applicable discounts.

 User authentication: The software should allow users to securely register, log in, and manage their account details.

f) Seat availability check: The software should query the seat reservation system to determine available seats on a selected train before allowing users to choose their preferred seats.

g) Seat selection: The software should provide an interactive seat map, allowing users to choose their preferred seats based on availability and other preferences, such as proximity to exits, restrooms, or dining facilities.

h) Reservation updates: The software should support modifying existing reservations, including changes to the travel date, time, or seat selection, subject to availability.

i) Multi-leg journey planning: The software should facilitate planning and booking of multi-leg journeys, allowing users to select seats and make reservations for each leg of the trip.

j) Special needs and accommodations: The software should allow users to indicate special needs or accommodations, such as wheelchair access, priority seating, or dietary preferences for onboard meals.

k) Fare calculation and discounts: The software should calculate the total fare for the selected journey, taking into account various factors such as travel class, discounts, promotions, and loyalty program benefits.

l) Payment processing: The software should securely process payments for reservations, using various payment methods such as credit/debit cards, mobile wallets, or loyalty points.

m) Reservation confirmation and ticket generation: The software should generate reservation confirmations and electronic tickets, which can be emailed to the user or stored within the user's account for easy access.

n) Integration with external systems: The software should integrate with various external systems, such as real-time train schedule updates, weather information, and location-based services for station information and directions.

o) User notifications and alerts: The software should send notifications and alerts to users about important updates related to their reservations, such as train delays, cancellations, or changes in boarding information.

p) Customer support and help: The software should provide access to customer support resources, such as FAQs, troubleshooting guides, and contact information for live support.

## 3.2 Performance requirements
Static numerical requirements:

a) The number of terminals to be supported: The system should support access from various devices, including desktops, laptops, tablets, and smartphones.

b) The number of simultaneous users to be supported: The system should handle at least 10,000 simultaneous users during peak hours.

c) Amount and type of information to be handled: The system should manage passenger information, ticket booking details, train schedules, and fare calculations.

Dynamic numerical requirements:

The system should process 95% of transactions in less than 1 second under normal workload conditions. During peak workload conditions, 90% of transactions should be processed in less than 3 seconds.

## 3.3 Usability Requirements

Usability requirements for the ATBS include:

a) Effectiveness: 95% of users should be able to complete the ticket booking process without assistance within 10 minutes.

b) Efficiency: The system should minimize the number of steps and user input required to complete a booking, reducing the average time spent on the process.

c) Satisfaction: User satisfaction should be at least 85%, as measured by post-booking user surveys.

## 3.4 Interface requirements

User interface elements for the ATBS include:

Name of item: Train Search 

1.
b) Description of purpose: Allows users to input travel details, such as origin, destination, and travel dates, to find available trains and later see and select any seat availability.

c) Source of input: User input

d) Valid range, accuracy, and/or tolerance: Travel dates should be within a valid range (i.e., not in the past), and locations should be valid Amtrak stations.

e) Units of measure: Dates, locations, and passenger information (e.g., name, age)

f) Timing: User-driven, as they input information

g) Relationships to other inputs/outputs: The search form is related to search results and ticket booking.

h) Screen formats/organization: The search form should be easy to understand and navigate, with clear input fields and buttons.

i) Window formats/organization: Search results should be displayed in a well-organized format, with filters and sorting options for users to narrow down their options.

j) Data formats: User input, such as dates and locations, should be stored and processed in standardized formats.

k) Command formats: Not applicable

l) End messages: Confirmation messages after successful ticket booking, and error messages for invalid inputs or unsuccessful transactions.

2.
a) Name of item: Seat Map

b) Description of purpose: To display a visual representation of the train car layout, allowing users to view and select available seats.

c) Source of input or destination of output: User input for seat selection, output from the seat reservation system.

d) Valid range, accuracy, and/or tolerance: Seat availability must be updated in real-time.

e)Units of measure: Seat numbers and car numbers.

f) Timing: Instantaneous seat selection and availability update.

g) Relationships to other inputs/outputs: Connected to user-selected travel date, time, and train.

h) Screen formats/organization: Interactive seat map with color-coded seat status (available, occupied, reserved).

3.
a) Name of item: User Account Management

b) Description of purpose: To allow users to register, log in, and manage their account details.

c) Source of input or destination of output: User input for account details and preferences.

d) Valid range, accuracy, and/or tolerance: Email verification for account creation, password strength requirements.

e) Units of measure: Text input fields for personal information and preferences.

f) Timing: Real-time account creation, log in, and account updates.

g) Relationships to other inputs/outputs: Connected to user authentication, reservation history, and loyalty program.

h) Screen formats/organization: User-friendly account management interface with clear labels and input fields.

4.
a) Name of item: Multi-leg Journey Planner

b) Description of purpose: To enable users to plan and book multi-leg journeys.

c) Source of input or destination of output: User input for origin, destination, and intermediate stops, output from the train schedule system.

d) Valid range, accuracy, and/or tolerance: Real-time schedule updates and seat availability.

e) Units of measure: Train numbers, station names, travel dates, and times.

f) Timing: Real-time search and planning based on user input.

g) Relationships to other inputs/outputs: Connected to the seat reservation system and train schedule system.

h) Screen formats/organization: Step-by-step planning interface with clear input fields and visual representation of journey legs.

5.
a) Name of item: Fare Calculation and Discounts

b) Description of purpose: To calculate and display the total fare for the selected journey, considering various factors such as travel class, discounts, promotions, and loyalty program benefits.

c) Source of input or destination of output: User input for travel class and preferences, output from the fare calculation system.

d) Valid range, accuracy, and/or tolerance: Accurate fare calculation based on the latest fares, discounts, and promotions.

e) Units of measure: Currency values.

f) Timing: Real-time fare calculation based on user input.

g) Relationships to other inputs/outputs: Connected to the seat reservation system and loyalty program.

h) Screen formats/organization: Clear fare breakdown with itemized list of charges, discounts, and final total.

6.
a) Name of item: Payment Processing

b) Description of purpose: To securely process payments for reservations using various payment methods.

c) Source of input or destination of output: User input for payment details, output from the payment processing system.

d) Valid range, accuracy, and/or tolerance: Secure and accurate payment processing with validation and verification.

e) Units of measure: Currency values, card details, and payment method identifiers.

f) Timing: Real-time payment processing and confirmation.

g) Relationships to other inputs/outputs: Connected to the reservation confirmation and ticket generation system.

h) Screen formats/organization: Secure payment input interface with clear fields, labels, and supported payment methods.

## 3.5 Logical database requirements

The ATBS database should store:

a) Types of information: Passenger details, ticket bookings, train schedules, and fare information

b) Frequency of use: Frequently accessed and updated as users interact with the system

c) Accessing capabilities: The system should allow authorized users to access and modify relevant data

d) Data entities and relationships: Entities include passengers, tickets, trains, and fares, with relationships defined between them

e) Integrity constraints: Ensure data consistency and prevent data corruption

f) Data retention requirements: Retain booking data for a defined period (e.g., 5 years)

## 3.6 Design constraints

Design constraints for the ATBS include:

a) Compliance with applicable data protection and privacy regulations:

The software must be designed to comply with data protection and privacy regulations such as the General Data Protection Regulation (GDPR) and the California Consumer Privacy Act (CCPA). This involves:

Obtaining user consent: The system must request and obtain explicit consent from users before collecting, processing, or storing their personal data.
Data minimization: The software should only collect the minimum amount of personal data necessary to fulfill its purpose.
Right to access, rectification, and deletion: Users should be able to access, modify, and request the deletion of their personal data stored in the system.
Data protection by design: The software should incorporate data protection principles from the design stage, such as encryption of sensitive data, access controls, and data pseudonymization.
Data breach notification: In case of a data breach, the software must have mechanisms in place to notify affected users and relevant authorities within the required timeframes.

b) Compatibility with commonly used web browsers and devices:

The software must be compatible with a wide range of web browsers and devices to ensure a consistent and user-friendly experience for all users. This includes:

Browser compatibility: The software should be tested and optimized for compatibility with popular web browsers such as Google Chrome, Mozilla Firefox, Microsoft Edge, and Apple Safari.
Device support: The software must have a responsive design that adapts to various screen sizes and resolutions, including desktops, laptops, tablets, and smartphones.
Progressive enhancement: The software should employ progressive enhancement techniques to ensure that core functionality is available even on older browsers or devices with limited capabilities, while providing an enhanced experience for users with modern browsers and devices.
Performance optimization: The software must be optimized to load quickly and perform well across different devices and network conditions, including slower connections and older hardware.

c) Accessibility requirements for users with disabilities:

The software must comply with accessibility standards such as the Web Content Accessibility Guidelines (WCAG) and the Americans with Disabilities Act (ADA) to ensure that it is accessible to users with disabilities. This includes:

Keyboard navigation: All interactive elements of the software should be accessible via keyboard-only navigation for users who cannot use a mouse or touch input.
Screen reader compatibility: The software must be compatible with screen readers, providing meaningful text alternatives for images, buttons, and other non-text content.
High contrast mode and adjustable text size: The software should support high contrast mode and adjustable text size to accommodate users with visual impairments.
Descriptive labels and instructions: Form fields, buttons, and other interactive elements should have clear, descriptive labels and instructions to assist users with cognitive disabilities or those using assistive technologies.
ARIA (Accessible Rich Internet Applications) attributes: The software should make use of ARIA attributes to enhance the accessibility of dynamic content and complex user interface components.

d) Integration with existing Amtrak systems:

The software must be designed to integrate seamlessly with existing Amtrak systems, such as ticketing, scheduling, and customer relationship management (CRM) systems. This may impose constraints on the choice of programming languages, frameworks, or communication protocols to ensure compatibility and smooth data exchange.

e) Scalability and performance:

The software must be designed to scale with increasing user demand and maintain consistent performance levels even during peak times. This may require the use of load balancing, caching, or other optimization techniques to prevent bottlenecks and ensure a fast and responsive user experience.

## 3.7 Software system attributes

a) Reliability: The ATBS should have a minimum uptime of 99.5%

b) Availability: The system should support checkpoint, recovery, and restart mechanisms to maintain availability

c) Security: The ATBS should employ encryption, access controls, and logging to protect user data and prevent unauthorized access

d) Maintainability: The system should be modular, with well-defined interfaces and low complexity for ease of maintenance

e) Portability: The ATBS should be designed to be compatible with different platforms and devices, using standardized technologies

## 3.8 Supporting information
The ATBS aims to address several problems currently faced by Amtrak passengers and the ticket booking process:

Lack of seat selection during booking: Passengers currently cannot choose their preferred seats while booking a ticket, leading to dissatisfaction and inconvenience. The ATBS will allow passengers to select their preferred seats during the booking process, providing a more personalized and comfortable travel experience.

Inefficient booking process: The existing ticket booking process may involve multiple steps and require redundant input from users, making it time-consuming and error-prone. The ATBS will streamline the process, reducing the number of steps and user input required, resulting in a more efficient and user-friendly experience.

Limited accessibility and user experience: The current system may not cater to users with disabilities or provide an optimal user experience across various devices and platforms. The ATBS will incorporate accessibility features and responsive design to accommodate a wider range of users and improve overall user satisfaction.

# 4. Verification
Verification approaches for the ATBS include:

a) Code reviews and inspections

b) Unit and integration testing

c) Performance testing

d) Usability testing

e) Security testing

# 5. Appendices 

## 5.1 Assumptions and dependencies

Some factors that can affect the requirements stated in the SRS:

Availability of third-party APIs: The ATBS may rely on third-party APIs for certain functionalities, such as real-time train schedules, fare information, or payment processing. Changes to these APIs, their availability, or terms of use may require updates to the SRS and affect the system's requirements.

Hardware and software compatibility: The ATBS may be designed to work on specific hardware and software platforms, including web browsers, mobile operating systems, and server infrastructure. Changes in these platforms, such as software updates or discontinuation of support, could affect the requirements in the SRS.

Regulatory and compliance requirements: The ATBS may be subject to various regulations and compliance requirements, such as data privacy laws or accessibility standards. Changes to these requirements could lead to updates in the SRS to ensure ongoing compliance.

Integration with existing systems: The ATBS might need to integrate with Amtrak's existing systems, such as reservation or customer management systems. Changes to these existing systems or their interfaces could affect the requirements in the SRS.

User preferences and behavior: The ATBS is designed based on assumptions about user preferences and behavior. Changes in user behavior or expectations, such as the adoption of new technologies or shifting user preferences, could require updates to the SRS to better accommodate users' needs.

Market and industry trends: The ATBS may need to adapt to emerging market and industry trends, such as increased demand for contactless ticketing, personalized travel experiences, or enhanced security measures. These trends could influence the requirements in the SRS and necessitate updates to the system.

## 5.2 Acronyms and abbreviations
ATBS: Amtrak Ticket Booking System

CSQS: Customer Service Quality Supervisor

EIC: Employee in Charge

eMD: eTicketing Mobile Device

LSA: Lead Service Attendant

OSHA: Occupational Safety & Health Administration

OSA: Operations Service Advisory

TA: Train Attendant

TSA: Transportation Security Administration
