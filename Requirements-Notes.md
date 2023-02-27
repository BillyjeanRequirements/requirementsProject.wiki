# General Requirement Statement Notes

## Product and Process Requirement 
A product requirement is a statement of what a product must do, its features, functionality, and characteristics. It defines the purpose and the expected outcome of the product. It is the set of specifications that the product must satisfy to meet customer expectations. Product requirements are typically driven by the customer, market demand, or business objectives, and they describe the deliverables that must be created

A process requirement is a statement of how something must be done, the procedures, steps, or methods to be followed to achieve a certain goal. It defines the steps, tools, and techniques that must be used to create or deliver a product. Process requirements are typically driven by quality, efficiency, or compliance needs, and they describe how the deliverables must be created.

## Functional and Nonfunctional Requirements
A functional requirement is a statement that describes what a system or product must do in order to meet its intended purpose. It specifies the behavior of the system or product, the features it should have, and the tasks it must be able to perform. In other words, functional requirements describe the actions that the system or product must be capable of performing to meet the user's needs

A non-functional requirement, on the other hand, is a statement that describes the characteristics of the system or product that are not directly related to its intended purpose or functionality. Non-functional requirements specify the quality attributes that the system or product should exhibit, such as its performance, reliability, scalability, maintainability, and usability.

## Requirements Construct
cite: Systems and software engineering — Life cycle processes — Requirements engineering 29148-2018 5.2.4

This section discusses the development of well-formed stakeholder requirements, system requirements, and system element requirements. A well-formed requirement should be qualified by measurable conditions, bounded by constraints, define system performance, and be verifiable. In addition, the section discusses the importance of using specific language to signal the presence of a requirement, as well as the use of conditions and constraints in the requirements engineering process. Finally, the section notes that requirements may be ranked or weighted to indicate priority, timing, or relative importance, and that requirements in scenario form depict the system's action from a user's perspective.

## Characteristics of individual requirements
cite: Systems and software engineering — Life cycle processes — Requirements engineering 29148-2018 5.2.5

This section discusses the characteristics of a well-formed requirement. The requirement must be necessary, appropriate, unambiguous, complete, singular, feasible, verifiable, correct, and conforming. A necessary requirement is essential and its absence would create a deficiency in the capability or characteristic that cannot be fulfilled by implementing other requirements. An appropriate requirement is detailed enough to be useful, but not so detailed as to limit implementation options. An unambiguous requirement can only be interpreted in one way, and it is stated simply and is easy to understand. A complete requirement describes the necessary capability, characteristic, constraint, or quality factor without needing additional information. A singular requirement states a single capability, characteristic, constraint, or quality factor. A feasible requirement can be realized within system constraints with acceptable risk. A verifiable requirement can be proven to the customer's satisfaction and is measurable. A correct requirement is an accurate representation of the entity need from which it was transformed. Finally, a conforming requirement follows an approved standard template and style for writing requirements.

## Requirements language criteria
cite: Systems and software engineering — Life cycle processes — Requirements engineering 29148-2018 5.2.7

This section provides guidance on how to write well-formed requirements by employing the characteristics outlined earlier. Requirements should state "what" is needed, not "how" to accomplish it. Vague and general terms should be avoided, such as superlatives, subjective language, and ambiguous terms. Open-ended, non-verifiable terms, comparative phrases, and loopholes should also be avoided. Terms that imply totality or incomplete references are difficult to verify and should be avoided. All assumptions made regarding a requirement should be documented and validated in one of the requirement's attributes or in an accompanying document. Lastly, definitions should be stated as declarative statements, not requirements.

## Requirements attributes
cite: Systems and software engineering — Life cycle processes — Requirements engineering 29148-2018 5.2.8

This section provides guidance on how to document and manage requirements through the use of descriptive attributes. The attributes should be associated with the requirements in the selected requirements repository. The important examples of requirements attributes include unique identification, version number, owner, stakeholder priority, risk, rationale, difficulty, and type. The type attribute aids in identifying relevant requirements and categorizing requirements into groups for analysis and allocation. Important examples of the requirements type attribute include functional/performance, interface, process requirements, quality (non-functional) requirements, usability/quality-in-use requirements, and human factors requirements. Each type of requirement represents a different aspect of the system and should be addressed to ensure that the system meets the stakeholder needs.
# Sample Requirement Statement
The software system shall provide a secure login and authentication process for users, ensuring that only authorized individuals have access to the system and its features.

## Characteristics of this individual requirement
Conforming: The Amtrak project requirements are consistent with standard templates and styles for writing requirements. This ensures that all requirements are presented in a consistent and standardized format, making it easier to understand and manage them.

Correct: The Amtrak project requirements accurately represent the entity need and the proposed system's desired functionality. They are derived from the project's goals and objectives, ensuring that the requirements accurately reflect what the system is intended to do.

Feasible: The Amtrak project requirements are realistic and can be implemented within the constraints of cost, schedule, and technical requirements. They consider the risks associated with the implementation of the system and are designed to minimize those risks.

Verifiable: The Amtrak project requirements are structured and worded in such a way that they can be verified to the customer's satisfaction. They are measurable, allowing the verification process to be more objective and effective.

Singular: The Amtrak project requirements state a single capability, characteristic, constraint, or quality factor. This ensures that each requirement is clear and concise, making it easier to understand and manage.

Complete: The Amtrak project requirements sufficiently describe the necessary capability, characteristic, constraint, or quality factor to meet the entity need without needing other information to understand the requirement. This ensures that all necessary requirements are included, reducing the likelihood of ambiguity or misinterpretation.

Unambiguous: The Amtrak project requirements are stated in such a way that they can be interpreted in only one way. They are simple and easy to understand, reducing the likelihood of misinterpretation or confusion.

Appropriate: The Amtrak project requirements are appropriate for the level of the entity to which they refer. They avoid unnecessary constraints on the architecture or design while allowing implementation independence to the extent possible.

Necessary: The Amtrak project requirements define essential capabilities, characteristics, constraints, and quality factors. If any requirement is not included, a deficiency in the system's functionality will exist, making it impossible to fulfill the entity's needs. The requirements are up-to-date and relevant, ensuring that they reflect the current needs and requirements of the project.

## Requirements language criteria
Requirements should state 'what' is needed, not 'how': The Amtrak project requirements specify what the system needs to do, rather than how it should do it. For example, "Passengers should be able to select a seat for their trip via the website" specifies the desired functionality of the system without dictating how it should be implemented.

Vague and general terms shall be avoided: The Amtrak project requirements avoid vague or general terms to ensure that the requirements are clear and unambiguous. For example, "Passengers must select a specific seat number from the available options displayed on the website" is a specific and unambiguous requirement that can be easily verified.

## Requirements attributes
Identification: Each requirement in the Amtrak project should be uniquely identified to enable traceability and configuration management throughout the project. For example, a unique identifier could be used to identify a requirement related to the seating selection feature, such as "SSR001" (Seating Selection Requirement 001).

Stakeholders:
1. Commuters - The highest priority should be given to the needs of the commuters who will be using the system, as they are the primary users and the success of the project will ultimately depend on how well their needs are met.

2. Amtrak - As the sponsor of the project, Amtrak has a vested interest in the successful implementation of the system, and should therefore have a high priority in terms of project requirements.

3. IT Department - The IT department responsible for implementing and maintaining the system should have a high priority to ensure that the system is secure, reliable, and maintainable.

4. Management - The management team responsible for overseeing the project should have a high priority to ensure that the project is completed on time, within budget, and meets the needs of all stakeholders.

5. Customer Service - The customer service team responsible for supporting the system should have a high priority to ensure that customer issues are resolved in a timely and effective manner.

7. Marketing - The marketing team responsible for promoting the system should have a high priority to ensure that the system is well-received by customers and generates the desired revenue for Amtrak.

8. Regulators - Any regulatory agencies or other external stakeholders that may have an impact on the project should have a high priority to ensure that all relevant laws and regulations are complied with.

9. Other stakeholders - Any other stakeholders that may have a vested interest in the project should be considered and prioritized accordingly.

Type: The seating selection requirement is a product requirement because it is a specific feature or capability that the system needs to have. It is a functional requirement because it specifies what the system needs to do (allow passengers to select their seat), rather than how it needs to do it. Additionally, non-functional requirements may include performance requirements, such as ensuring that the website response time is within a specified limit, or usability requirements, such as ensuring that the website is user-friendly and easy to navigate.