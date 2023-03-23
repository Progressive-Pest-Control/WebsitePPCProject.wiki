# Progressive Pest Control BRS
## Progressive Pest Control Website Development Revision # 0000
## Table of Contents 
## List of Figures 
## List of Tables 
## Definitions
## References 
## Acronyms and Abbreviations  





# SWEBOK Ch. 1 Section 5.1
## 5.1 System Definition Document 
- User requirements document 
- Concept of operations document 
- This document records the system requirements. 
- It defines the high-level system requirements from the domain perspective. 
- Its readership includes representatives of the system users/customers, its content must be couched in terms of the domain. 
- The document lists the system requirements along with background information about the overall objectives for the system, its target environment and a statement of the constraints, assumptions, and nonfunctional requirements. 
- May include conceptual models --> help aid with system context, usage scenarios, principal domain entities, as workflows. 
# 29148-2018 8.2
## Business Requirements Specification 
### 8.2.1 General 
- The BRS describes the organization's motivation for why the system is being developed or changed, defines processes and policies/rules under which the system is used and documents the top-level requirements from the stakeholder perspective. 
- Expresses the needs of users / operators / maintainers.
- Specific, precise, unambiguous manner. 
- Business environment --> BRS describes how the organization is pursuing new business or changing the current business in order to fit a new business environment.
- How to utilize the system as a means to help business. 
- Stakeholders are active participants in the BRS. 
- NOTE 1 ISO/IEC/IEEE 15289 provides guidance to include business and organizational requirements in the system requirements specification. This document includes these requirements in the BRS since the contents are specified from the perspective of business management.
- NOTE 2 The BRS is often identified with the stakeholder requirement specification (StRS) in many industries. Users of this document can combine the StRS with BRS according to the users’ environment.
- NOTE 3 The stakeholder requirements and business requirements are distinguished in The Guide to the Business Analysis Body of Knowledge (BABOK) as follows: Business Requirements are high-level statements of the goal, objectives, or needs of the enterprise. They describe why a project is initiated, what the project will achieve,
and which metrics can be used to measure the project's success. Stakeholder Requirements are statements of the needs of a particular stakeholder or class of stakeholders. They describe the needs that a given stakeholder has and how that stakeholder will interact with a solution. Stakeholder Requirements serves as a bridge between Business Requirements and the various classes of solution requirements.
### 8.2.2 BRS example outline 
![image](https://user-images.githubusercontent.com/89869300/222930372-62111bdb-8e90-4eec-b77d-5d5613b02b0d.png)
# 29148-2018 9.2
## General content 
### 9.2.1 Identification 
- Title 
- Revision notice 
### 9.2.2 Front matter 
- Table of contents
- a list of figures 
- a list of tables 
### 9.2.3 Definitions 
- Provide definitions for any words or phrases that have special meaning beyond normal dictionary definitions. 
### 9.2.4 References 
- Include the following information regarding references:
a) provide a complete list of all documents referenced elsewhere;
b) identify each document by title, report number (if applicable), date and publishing organization; and
c) specify the sources from which the references can be obtained.
This information may be provided by reference to an appendix or to another document. The references information should be subdivided into a ’Compliance’ section, containing references to those cited documents containing requirements which are included by that citation and a ‘Guidance’ section, containing reference to those cited documents containing information, but no requirements.
### 9.2.5 Acronyms and abbreviations 
- Spell out or define all used in the documents.
# 29148-2018 9.3
## Business requirements specification content 
### 9.3.1 BRS overview 
- This subclause defines the normative content of the business requirements specification (BRS). The project shall produce the following information item content in accordance with the project’s policies with respect to the business requirements specification. Organization of the content such as the order and section structure may be selected in accordance with the project’s information management policies.
### 9.3.2 Business purpose 
- Describe at the organization level the reason and background for which the organization is pursuing new business or changing the current business in order to fit a new management environment. In this context it should describe how the proposed system will contribute to meeting business objectives
### 9.3.3 Business scope 
- Define the business domain under consideration by:
a) identifying the business domain by name;
b) defining the range of business activities included in the business domain concerned. The scope can be defined in terms of divisions in the organization and external entities that relate directly to the business activities, or functions to be performed by the business activities. It is helpful to show environmental entities that are outside of the scope;
c) describing the scope of the system being developed or changed. The description includes assumptions on which business activities are supported by the system.
### 9.3.4 Business overview 
- Describe major internal divisions and external entities of the business domain concerned and how they are interrelated. A diagrammatic description is recommended.
### 9.3.5 Major stakeholders 
- List the major stakeholders or the classes of stakeholders and describe how they will influence the organization and business, or can be related to the development and operation of the system.
### 9.3.6 Business environment 
- Define external and internal environmental factors that should be taken into consideration in understanding the new or existing business and eliciting the stakeholder requirements for the system to be developed or changed. The environmental factors should include possible influences to the business and consequently the system from external conditions like market trends, laws and regulations, social responsibilities and technology base.
### 9.3.7 Mission, goals, and objectives 
- Describe the business results to be obtained through or by the proposed system.
### 9.3.8 Business model 
- Describe methods by which the business mission is expected to be achieved. The description should be concentrated on the methods supported by the system to be developed or changed with the items such as product and services, geographies and locales, distribution channels, business alliance and partnership, and finance and revenue model.
### 9.3.9 Information environment 
- Describe the overall strategy for the organization level decisions on common bases for multiple information systems. It should include the following items.
a) project portfolio – when multiple system projects are running or planned to pursue the same business goal, the priority, relative positioning and possible constraints come from the portfolio management strategy.
b) long term system plan – when common system infrastructure or architecture has been decided or planned, it should be described as constraints on possible design decisions.
c) database configuration – an organization level database configuration plan and possible constraints on availability and accessibility of organization global data should be specified.
### 9.3.10 Business processes 
- Provide description of the procedures of business activities and possible system interfaces within the processes. The purpose of this information item is to represent how and in which context the system supports the business activities. In general, business processes make an ordered structure with decomposition and classification. Each business process should be uniquely named and numbered in the structure. The description of the individual business process should be represented as a diagram representing a sequence of activities.
### 9.3.11 Business operational policies and rules 
- Describe logical propositions applied in conducting the business processes. The propositions may be conditions to start, branch and terminate the sequence of the business activities in the business processes; criteria for judgment in the business processes; or formula to evaluate a quantity, which will likely be addressed in functional requirements in the SyRS and SRS. The policies and rules shall be uniquely named and numbered, and shall be referenced in the description of the business processes.
### 9.3.12 Business operational constraints 
- Describe conditions to be imposed in conducting the business process. The conditions may be on a performance constraint (e.g., the process shall be finished within a day after the triggering event occurs), or may be from a management requisite such as 'every occurrence of the process shall be monitored and recorded'.
### 9.3.13 Business operational modes
- Describe methods to conduct the business operation in an unsteady state, for example, a state when business operations might be extremely busy due to some intensive occurrence of events. An unsteady state of business operation includes a manual operation mode when the proposed system is not available due to some unexpected situation like an accident or natural disaster.
### 9.3.14 Business operational quality 
- Define the level of quality required for the business operation. For example, a business process may address required urgency with higher priority than the reliability of the business process.
### 9.3.15 Business structure 
- Identify and describe the structures in the business relevant to the system, such as organizational structure (divisions and departments), role and responsibility structures, geographic structures and resource sharing structures. There may be a need to align the system functions to these structures and to support future structural changes.
### 9.3.16 High-level operational concept 
- Describe the proposed system in a high-level manner, indicating the operational features that are to be provided without specifying design details. The following information should be included:
a) operational policies and constraints;
b) description of the proposed system;
c) modes of system operation;
d) user classes and other involved personnel; and
e) support environment.
### 9.3.17 High-level operational scenarios 
- Describe examples of how users/operators/maintainers will interact with the system in important contexts of use. The high-level scenarios are described for an activity or a series of activities of business processes supported by the system. The scenarios should be uniquely named and numbered and should be referenced in the description of the business processes in 9.3.9.
### 9.3.18 Other high-level life-cycle concepts
- Describe how the system of interest is to be acquired, deployed, supported and retired. 
### 9.3.19 Project constraints 
- Describe constraints to performing the project within cost and schedule.






