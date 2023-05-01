# Software Requirements Specification 
# Version 1.0 
# May 1, 2023
# Progressive Pest Control Website System 
# Spence Van Tiem 
# Table of Contents
1. Introduction 

1.1 Purpose 

Delineate the purpose of the software to be specified. 

1.2 Scope 

Describe the scope of the software under consideration by 

a) Identifying the software product(s) to be produced by name (e.g., Host DBMS, Report Generator, etc.); 

b) Explaining what the software product(s) will do; 

c) Describing the application of the software being specified, including relevant benefits, objectives, and goals; 

d) Being consistent with similar statements in higher-level specifications (e.g., the system requirements specification), if they exist.  

1.3 Product overview 

1.3.1 Product perspective 

Define the system's relationship to other related products. 

If the product is an element of a larger system, then relate the requirements of that larger system to the functionality of the product covered by the SRS. 

If the product is an element of a larger system, then identify the interfaces between the product covered by the SRS and the larger system of which the product is an element. 

A block diagram showing the major elements of the larger system, interconnections, and external interfaces can be helpful. 

Describe how the software operates within the following constraints: 

a) System interfaces; 

b) User interfaces; 

c) Hardware interfaces; 

d) Software interfaces;  

e) Communications interfaces; 

f) Memory; 

g) Operations;  

h) Site adaptation requirements. 

1.3.2 Product functions 

Provide a summary of the major functions that the software will perform. For example, an SRS for an accounting program may use this part to address customer account maintenance, customer statement, and invoice preparation without mentioning the vast amount of detail that each of those functions requires. 

Sometimes the function summary that is necessary for this part can be taken directly from the section of the higher-level specification (if one exists) that allocates particular functions to the software product. 

Note that for the sake of clarity 

a) The product functions should be organized in a way that makes the list of functions understandable to the acquirer or to anyone else reading the document for the first time. 

b) Textual or graphical methods can be used to show the different functions and their relationships. Such a diagram is not intended to show a design of a product, but simply shows the logical relationships among variables.  

1.3.3 User characteristics 

Describe those general characteristics of the intended groups of users of the product including characteristics that may influence usability, such as educational level, experience, disabilities, and technical expertise. This description should not state specific requirements, but rather should state the reasons why certain specific requirements are later specified in specific requirements in subclause 9.5.9.  

1.3.4 Limitations 

Provide a general description of any other items that will limit the supplier's options, including 

a) Regulatory policies; 

b) Hardware limitations (e.g., signal timing requirements); 

c) Interfaces to other applications; 

d) Parallel operation; 

e) Audit functions; 

f) Control functions; 

g) Higher-order language requirements; 

h) Signal handshake protocols (e.g., XON-XOFF, ACK-NACK); 

i) Quality requirements (e.g., reliability) 

j) Criticality of the application; 

k) Safety and security considerations. 

l) Physical/mental considerations  

1.4 Definitions 

 

 

Provide definitions for any words or phrases that have special meaning beyond normal dictionary definitions. 

2. References 

 

Provide a complete list of all documents referenced elsewhere; 

Identify each document by title, report number (if applicable), date and publishing organization; 

Specify the sources from which the references can be obtained. 

This information may be provided by reference to an appendix or to another document. The references information should be subdivided into a 'Compliance' section, containing references to those cited documents containing requirements which are included by that citation and a ‘Guidance' section, containing reference to those cited documents containing information, but no requirements. 

3. Requirements 

Specify all of the software requirements to a level of detail sufficient to enable designers to design a software system to satisfy those requirements.  

Specify all of the software requirements to a level of detail sufficient to enable testers to test that the software system satisfies those requirements. 

At a minimum, describe every input (stimulus) into the software system, every output (response) from the software system, and all functions performed by the software system in response to an input or in support of an output. 

The specific requirements should: 

a) Be stated in conformance with all the characteristics described in subclause 5.2 of this International Standard. 

b) Be cross-referenced to earlier documents that relate. 

c) Be uniquely identifiable.  

3.1 Functions 

Define the fundamental actions that have to take place in the software in accepting and processing the inputs and in processing and generating the outputs, including 

a) Validity checks on the inputs 

b) Exact sequence of operations  

c) Responses to abnormal situations, including 

1) Overflow 

2) Communication facilities 

3) Error handling and recovery 

d) Effect of parameters 

e) Relationship of outputs to inputs, including 

1) Input/output sequences 

2) Formulas for input to output conversion 

It may be appropriate to partition the functional requirements into subfunctions or subprocesses. This doeswe not imply that the software design will also be partitioned that way.  

3.2 Performance requirements 

Specify both the static and the dynamic numerical requirements placed on the software or on human interaction with the software as a whole. 

Static numerical requirements may include the following: 

a) The number of terminals to be supported; 

b) The number of simultaneous users to be supported; 

c) Amount and type of information to be handled. 

Static numerical requirements are sometimes identified under a separate section entitled Capacity. 

Dynamic numerical requirements may include, for example, the numbers of transactions and tasks and the amount of data to be processed within certain time periods for both normal and peak workload conditions. 

The performance requirements should be stated in measurable terms. 

For example, 

95 % of the transactions shall be processed in less than 1 second. 

rather than, 

An operator shall not have to wait for the transaction to complete.  

3.3 Usability Requirements 

Define usability (quality in use) requirements. Usability requirements and objectives for the software system include measurable effectiveness, efficiency, and satisfaction criteria in specific contexts of use.  

See [https://www.clarrus.com/resources/articles/software-quality-attributes/](https://www.google.com/url?q=https%3A%2F%2Fwww.clarrus.com%2Fresources%2Farticles%2Fsoftware-quality-attributes%2F&sa=D&sntz=1&usg=AOvVaw2U_KpAvbZf3royVgpe3EJC)  

3.4 Interface requirements 

Define all inputs into and outputs from the software system. The description should complement the interface descriptions in 9.5.3.3.1 through 9.5.3.3.5, and should not repeat information there. 

Each interface defined should include the following content: 

a) Name of item; 

b) Description of purpose; 

c) Source of input or destination of output; 

d) Valid range, accuracy, and/or tolerance; 

e) Units of measure; 

f) Timing; 

g) Relationships to other inputs/outputs; 

h) Screen formats/organization; 

i) Window formats/organization; 

j) Data formats; 

k) Command formats; 

l) Endmessages.  

3.5 Logical database requirements 

Specify the logical requirements for any information that is to be placed into a database, including: 

a) Types of information used by various functions; 

b) Frequency of use;  

c) Accessing capabilities; 

d) Data entities and their relationships; 

e) Integrity constraints; 

f) Data retention requirements.  

3.6 Design constraints 

Specify constraints on the system design imposed by external standards, regulatory requirements, or project limitations.  

3.7 Software system attributes 

Specify the required attributes of the software product. The following is a partial list of examples: 

a) Reliability - Specify the factors required to establish the required reliability of the software system at time of delivery. 

b) Availability - Specify the factors required to guarantee a defined availability level for the entire system such as checkpoint, recovery, and restart. 

c) Security - Specify the requirements to protect the software from accidental or malicious access, use modification, destruction, or disclosure. Specific requirements in this area could include the need to: 

1) Utilize certain cryptographic techniques; 

2) Keep specific log or history data sets; 

3) Assign certain functions to different modules; 

4) Restrict communications between some areas of the program; 

5) Check data integrity for critical variables; 

6) Assure data privacy. 

d) Maintainability - Specify attributes of software that relate to the ease of maintenance of the software itself. These may include requirements for certain modularity, interfaces, or complexity limitation. Requirements should not be placed here just because they are thought to be good design practices.  

e) Portability - Specify attributes of software that relate to the ease of porting the software to other host machines and/or operating systems, including: 

1) Percentage of elements with host-dependent code; 

2) Percentage of code that is host dependent; 

3) Use of a proven portable language; 

4) Use of a particular compiler or language subset; 

5) Use of a particular operating system.  

3.8 Supporting information 

The SRS should contain additional supporting information including  

a) Sample input/output formats, descriptions of cost analysis studies, or results of user surveys; 

b) Supporting or background information that can help the readers of the SRS; 

c) A description of the problems to be solved by the software; 

d) Special packaging instructions for the code and the media to meet security, export, initial loading, or other requirements. 

The SRS should explicitly state whether or not these information items are to be considered part of the requirements.  

4. Verification 

Provide the verification approaches and methods planned to qualify the software. The information items for verification are recommended to be given in a parallel manner with the information items in subclause 9.5.10 to 9.5.17.  

(parallel to subsections in Section 3) 

5. Appendices 

5.1 Assumptions and dependencies 

List each of the factors that affect the requirements stated in the SRS. These factors are not design constraints on the software but any changes to these factors can affect the requirements in the SRS. For example, an assumption may be that a specific operating system will be available on the hardware designated for the software product. If, in fact, the operating system is not available, the SRS would then have to change accordingly.  

5.2 Acronyms and abbreviations








# Introduction 
## 1.1 Purpose 
The purpose of this document is to present a detailed description of the Progressive Pest Control website. It will explain the purpose and features of the system, the interfaces of the system, what the system will, how the system will do it, the constraints under which it must operate, system maintenance and upkeep, along with future releases and bug handling. This document is intended for the use of stakeholders, Patrick Van Tiem, PPC owner, his employees, client, as well as the software developers. The SRS document for the development of the PPC website will be proposed to the majority stakeholder, owner, Patrick and his PPC team for its approval.  
## 1.2 Scope 
This software system will be a web application for the business Progressive Pest Control. This system will be designed to maximize PPC's productivity by providing tools and features to assist in employee and client scheduling, employee pay, client payment, and several web app pages which include, about us, contact us, schedule a visit, our team, client portals, employee portals, and services offered. Previously, PPC did not have a website and performed these tasks manually, by phone, or in person. At the surface level, this system will provide PPC with a website that will be attractive to potential customers looking for pest control service but more specifically, will provide an internal system that will manage employees and current clients. The internal system will allow clients and employees to login and schedule appointments, pay current invoices, view previous jobs, update personal information, see job information, employee pay, retirement accounts, manage time off, and submit timecards. 
## 1.3 Product overview
### 1.3.1 Product perspective 
This system has various features that are geared towards different users. The website is intended for the use of attracting potential clients who are seeking pest control services. The website will allow potential customers to learn about PPC, the services they offer, and schedule a job. The client and employee portal are geared towards PPC employees and current clients. These portals will allow for employees and clients to schedule appointments, view schedules, pay current invoices, view previous jobs, update personal information, see job information, employee pay, retirement accounts, manage time off, and submit timecards.
This system is intended to be used by individuals in the Metro Detroit area. 
### 1.3.2 Product functions 
1. Build a high level functional website for Progressive Pest Control. 
2. Website shall have pages about us, contact us, schedule a visit, our team, and services offered. 
3. Website shall have a built in scheduler. 
4. Website shall have a client portal login which allows current PPC clients to login and schedule appointments, view schedules, pay current invoices, view previous jobs, update personal information, and see job information. 
5. Website shall accept all credit card payments.
6. Website shall have credit card authenticator. 
7. Website shall have automated e-mail responses for booking job, invoices, and updates to account. 
8. Website shall have an employee portal that allows for employee pay, retirement accounts, manage time off, submit timecards, view job schedule, client information, job information, client accounts, and take on-site payments. 
9. Website shall use some form of a database.
### 1.3.3 User characteristics 
1.  Patrick Van Tiem -- Educational level - high school diploma -- 30 years experience working within QuickBooks / PPC internal system -- Lacking technical experience in computers / will need specific training -- No disabilities

2. Spence Van Tiem -- Senior level Software Engineering Student -- 4 years of undergraduate experience -- 1st time making, managing, and up keeping a business website -- 1st time creating client / employee portals -- No disabilities -- No usability problems -- Significant technical experience with computers / code / website

3. PPC Clients / Employees / End-users -- This group of users is where PPC may encounter significant problems -- Avg. Client age 55 and older -- May not have access to internet / reliable computer -- 35% of customers over age 65 may have little to none experience with computers, internet, websites, ect. - Educational level varies from non-educated to Doctors / Masters -- Several PPC clients have known disabilities. Blind, health problems, prosthetics, prohibiting their abilities to use website. Must have accessibility features.
### 1.3.4 Limitations 
1. Interfacing the database with the UI
2. Connecting the client and employee portals to the Web app. 
3. Interfacing the online payment and credit card authenticator. 
4. Safety and security for client data. 
5. Storing personal information including payment information, email, addresses, names. 
6. No software team to maintain web app.
7. Post deployment all new releases will come from PPC internal. 
8. Current systems very outdated. 2000 Dell. 
9. Transfer of data from 2000 version QuickBooks. 
10. Paper business nothing done online. 
### 1.4 Definitions 
1. Progressive Pest Control: Pest control company servicing the Metro Detroit area for carpenter ants, bees, wasps, mosquitos, rats, mice, and other select inspects and critters. 
2. User interface: UI is the point of contact between humans and computers. Ex. screens, sounds, overall style, and responsiveness are all elements of UI. 
3. Database: an organized collection of structured information, data, typically stored electronically in a computer system. 
4. Pest control: is the regulation or management of a species defined as a pest; such as any animal, plant or fungus that impacts adversely on human activities or environment. 
5. Action Thresholds: An action threshold is the point at which a pro takes action to reduce a pest's numbers. 
6. Application: Applying a product to manage pests. 
7. Bait: A product manufactured with food or other materials that pests consume. They often contain an active ingredient that helps control the pests. Other baits may not contain an active ingredient and are used for monitoring pest activity.
8. Bait stations: Bait stations are containers used to house bait for pests such as ants, cockroaches or rodents.  Stations vary in appearance depending on type and model. Typically placed near harborage areas, a bait station should allow for easy monitoring of bait levels, sometimes by using clear view ports.
# References 
1. Orkin.com - https://www.orkin.com/pests/definition-of-terms
2. SRS Section Explanations Doc - Professor Greenwell 
3. Draw.io
4. SWEBOK
5. Florida Gulf Coast Software Engineering Department
6. Online Shopping SRS - https://dipeshagrawal.files.wordpress.com/2018/07/docuri-com_online-project.pdf
7. Web Publishing System SRS authored by Joan, Paul, Bobbie, and Charles. Michigan State University Students. 
8. https://www.modernanalyst.com/Careers/InterviewQuestions/tabid/128/ID/1168/What-are-the-four-fundamental-methods-of-requirement-verification.aspx#:~:text=ANSWER,or%20system%20with%20increasing%20rigor.
# Requirements 
## 3.1 Functions 

1. Client pays for invoice via payment portal: #A1-0000: Actor: PPC client (website user): Goal: User pays for completed job through Progressive Pest Control payment portal. 

Preconditions: User is an existing Progressive Pest Control client and has a registered account.


User must provide valid username and password to access their client payment portal.
User must provide valid credit card information.
If system validates the user credit card information, user prompted to submit payment.
Once payment is processed, the user will be emailed a receipt to their email address stored on file. Alternate Path:
User doesn’t remember their username or password. User must go through the forgot username or password process or call the Progressive Pest Control hotline to retrieve their valid information.
User provides an invalid credit card. User must be allowed to reenter no more than 3 times. User will be notified that payment processing was unsuccessful. User must call the Progressive Pest Control hotline to pay over the phone or mail in a check.
System verifies the user is down and is unable to retrieve login or payment information a. User’s device isn’t connected to the network. Notify the user and ask to connect to the network and retry. b. Progressive Pest Control system is down. Notify the user and ask them to call Progressive Pest Control hotline, retry at a later time, or mail in a check. Provide a report button that sends Progressive Pest Control administrator, who will reach out via text / phone call / email for troubleshooting. Postconditions:
User’s bill will be updated as completed and paid. Invoice will be marked as paid and removed from client’s payment portal.


Use case summary:

Use case #A1-0000, describes the systems ability to allow the user to pay online via the Progressive Pest Control payment portal. The user is paying an invoice for a completed PPC job. Outlined are several preconditions, alternate paths, and postconditions. The actor, needs to be an active PPC client and have a registered or register for an account. Along with a valid account, the user needs a valid credit card to be able to input their information have the system verify it and successfully pay their invoice.

2. Register client for PPC client portal: #A1-0001: Actor: PPC client (website user): Goal: User registers for the PPC client portal and account creation. Preconditions: User can only register if they are an existing Progressive Pest Control account #.

User must provide a valid Progressive Pest Control account #
User must create a valid username.
User must create a valid password.
User must provide valid personal information. (First/last name, address, phone number, email address)
User must select a security question from the list provided and enter their answer.
If system validates the users account # and provided information valid, PPC client portal account created, and email confirmation sent to users email address. Alternate Path:
User doesn’t provide a valid username. User will be notified of the invalid character usage in username and be prompted to reenter a new username.
User provides an invalid password. User will be notified of the invalid password and provided the valid password format and be prompted to reenter a new password.
User fails to provide personal information. User will be notified of missing information.
User fails to provide select security question or provide security answer, User will be notified of missing information.
System verifies the user is down and is unable to retrieve user registration information. a. User’s device isn’t connected to the network. Notify the user and ask to connect to the network and retry. b. Progressive Pest Control system is down. Notify the user and ask them to call Progressive Pest Control hotline, retry at a later time, or mail in a check. Provide a report button that sends Progressive Pest Control administrator, who will reach out via text / phone call / email for troubleshooting. Postconditions:
User’s PPC client portal is created, and user can access account via successful login.
Use case summary: Use case #A1-0001, allows a PPC client with a valid account # to create a client portal account via the online PPC website. The user needs to create valid username and password, provide various accounts of personal information and security questions/answers. After system validation, account will be created, email confirmation sent, and user will be able to login.

Use case diagram:

![image](https://user-images.githubusercontent.com/89869300/235477202-e913a96b-1719-410b-a965-59fe22aee2a0.png)

3. Client shall be able to login to client portal. 
4. Employee shall be able to login to employee portal. 
5. Forgot password
6. Sign up / register for portals 
7. Scheduler, schedule job, cancel job (within 24 hours notice), employee schedules. 
8. Payment authenticator
9. Automated e-mail generator. 
10. User clicks
11. User inputs via keyboard 
12. User inputs via touch screen


## 3.2 Performance requirements 
1. The system shall have a time to title of less than 450 ms. 
2. The system shall have a time to start render of less than 1000 ms. 
3. The system shall have a time to interact of 1.5s or less. 
4. The system shall maintain an error rate of 1% or less. 
5. The system shall maintain a bounce rate of less than 10%.
6. The system shall maintain an average time on page of 3 minutes or more.
7. Payment transaction shall process in less than 3s. 
8. Schedule requests shall be achieved in less than 3s. 
9. Automated e-mail shall send within 20-30s of booking or invoice payment.  
## 3.3 Usability requirements 
1. Availability: the system shall be easy to access. The system shall use GoDaddy for the web hosting platform and be compatible with users devices. IOS, Windows, Android, Mobile phone, tablet, laptop, desktop. 
2. Clarity: The system shall implement simple design which minimizes user distractions and confusions. Easy to understand fonts and color schemes, UI UX design. 
3. Recognition: The system shall keep the user learning curve as short as possible. The website will maintain standard website layout to prevent users from having to learn a new website. 
4. Credibility
5. Relevance: The system shall implement a creative and engaging content to attract new clients. The homepage shall feature an attention grabbing video of PPC. 
## 3.4 Interface requirements 
1. The system is developed for android, ios, and windows. 
2. The system will integrate JavaScript libraries.
3. The system will support Windows 32 or 64 bit. 
4. The system shall integrate third-party plugins for payment center, scheduler, and portals. 
5. The system will use email format xxxxxxxxxxxxx@your-website.com
6. Main menu screen

Item Create New Account
Purpose Allow user to be redirected to the Registration Subsystem (3.1.2)
Input Mouse click
Output Redirect the user to the Registration Subsystem (3.1.2)
Validity Click within the button
Error Handling There should be no error
Relationships None 

Item Login with Existing account
Purpose Allow user to be redirected to the Login Subsystem (3.1.3)
Input Mouse click
Output Redirect the user to the Login Subsystem (3.1.3)
Validity Click within the button
Error Handling There should be no error
Relationships None 

Item User ID Field
Purpose Entry field for the User Login ID
Input Keyboard
Output User ID typed is displayed in the text field
Validity Alphanumeric characters
Error Handling There should be no error
Relationships None 

Item Password Field
Purpose Entry field for the User’s Login Password
Input Keyboard
Output User Password will be represented by asterisks
Validity Alphanumeric characters
Error Handling There should be no error
Relationships None 

## 3.5 Logical database requirements 
The system must store all the user and employee account information records. All the data shall be stored in text-based files. 
## 3.6 Design constraints 
1. Cost: Website will have a hard budget constraint. Budget estimates need to be accurately presented to owner.
2. Market rates, hourly costs, overall budget
3. Copyright: copyrights of other competitors may prohibit some functions of the website.
4. Scope, time, cost, QUALITY.
## 3.7 Software system attributes 
1. Available: PPC system shall provide around the clock availability. 
2. Scalability: PPC system shall provide sufficient infrastructure to support website and visitors. 
3. Security: PPC system shall implement password encryptions, security questions, data encryption to protect client information. 
4. PPC system shall implement current trends and technologies. 
## 3.8 Supporting information
1. Prototype

https://spencevantiem.wixsite.com/progressive-pest-con 
# Verification 
1. Inspection: Inspection is the nondestructive examination of a product or system using one or more of the five senses (visual, auditory, olfactory, tactile, taste).  It may include simple physical manipulation and measurements.
2. Demonstration: is the manipulation of the product or system as it is intended to be used to verify that the results are as planned or expected.
3. Test: is the verification of a product or system using a controlled and predefined series of inputs, data, or stimuli to ensure that the product or system will produce a very specific and predefined output as specified by the requirements.
4. Analysis: is the verification of a product or system using models, calculations and testing equipment.  Analysis allows someone to make predictive statements about the typical performance of a product or system based on the confirmed test results of a sample set or by combining the outcome of individual tests to conclude something new about the product or system.  It is often used to predict the breaking point or failure of a product or system by using nondestructive tests to extrapolate the failure point.


# Appendices 
## 5.1 Assumptions and dependencies 
1. Internet 
2. Mobile device, tablet, desktop, laptop. 
3. Operating system 
4. Current PPC client for portal 
5. Current PPC employee for portal
6. Metro Detroit Residency 
## 5.2 Acronyms and abbreviations 
PPC: Progressive Pest Control 1. Introduction 

