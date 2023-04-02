# SWEBOK Ch. 1 Section 3
## Elicitation Process 
- Requirements elicitation is concerned with the origins of software requirements. 
- Requirements elicitation is concerned with how the software engineer can collect them. 
- Elicitation is the first stage in building an understanding to the problem the software is required to solve. 
- Human activity 
- Identify stakeholders
- Establish relationships -- Development team and the customer
- Effective communication between various stakeholders is a fundamental principle of good elicitations. 
- Communication is continuous throughout the entire duration of the project. 
- A critical part of requirements elicitation is informing the project scope. 
- Provide a description of the software being specified and its purpose and prioritizing the deliverables to ensure the clients highest priority is satisfied. 
- The description must be scalable and extensible to accept further requirements. 
### Four Sources of Requirements 
- Goals: Business concern, high level objectives of the software. 
- Domain knowledge: acquire or have available knowledge about the application domain. 
- Stakeholders
- Business rules: constrain or define statements that are associated to some aspect of the structure or the behavior of the business itself.
- Operational environment 
- Organizational environment 

### Four Common Techniques 
- Interviews: interviewing stakeholders
- Scenarios: provide a valuable means for providing context to the elicitation of user requirements. 
- Prototypes: tool used to clarify ambiguous requirements. 
- Facilitated meetings: try to achieve a summative effect, whereby a group of people can bring more insight into their software requirements than by working individually. 
- Observation
- User stories: commonly used in adaptive methods, short high level descriptions of required functionality expressed in customer terms. 
- Other techniques

## Behavioral Requirements 
- The process for capturing engineering requirements is known as elicitation which is broken down into analysis, specification, validation, and software requirements specification. 
-The requirements process is broken down into four very specific categories. During the final phase, software specification, the process supports the elicitation of behavioral requirements. 
- Behavioral requirements characterize what a system's behavior is to be. These requirements are satisfied or not by what the system does when it runs. 

## Fundamental Challenges 
- Eliciting requirements is one of the most challenging aspects of software engineering. 
- Some challenges include: 
- 1. Understanding the user's needs: Requirements are vaguely defined or may not provide clarity. Engineers will struggle to understand the true needs. 
- 2. Managing stakeholders: With many different stakeholders, with different goals and priorities, it becomes difficult to manage and satisfy all of the requirements. 
- 3. Identifying and mitigating risks: What are the risks associated with the requirements? Security and scalability issues for example. 
- 4. Handling ambiguity: Requirements are often times ambiguous, making it difficult for the engineers to understand what the system should do. 
- 5. Evolving technology
- 6. Balancing feasibility, cost and time
- 7. Maintaining traceability: Ensure that all requirements are met and any changes are tracked. Organization. 

## My Process 
- PPC goals:
- 1. Build a website for PPC
- 2. Implement a customer portal 
- 3. Implement an employee portal 
- 4. Allow for customers to pay online via credit card
- 5. Implement an online scheduler
- 6. Implement employee hour logging abilities 
- 7. Extract data from existing system 
- 8. Website goals include, company description page, contact us, testimonies, general insect information, and at home solutions. 
- Stakeholders: 
- Spence Van Tiem - Developer
- Patrick Van Tiem - Owner
- PPC customer - User
- PPC employee - User
- Business Rules: 
- PPC must be under specific licensing according to Michigan Agriculture Department.
- PPC must abide by all Michigan Agriculture Departments law specific to Pest Control companies.
- PPC employees must have there technician license.
- PPC must use law abiding pesticides.
- PPC must abide by environmental laws.
- All this information / licenses must be displayed on PPC website.
- Use Cases: 
- Client pays for invoice via payment portal: 
#A1-0000: Actor: PPC client (website user): Goal: User pays for completed job through Progressive Pest Control payment portal. 
Preconditions: User is an existing Progressive Pest Control client and has a registered account. 
1.	User must provide valid username and password to access their client payment portal.
2.	User must provide valid credit card information. 
3.	If system validates the user credit card information, user prompted to submit payment.
4.	Once payment is processed, the user will be emailed a receipt to their email address stored on file. 
Alternate Path: 
1.	User doesn’t remember their username or password. User must go through the forgot username or password process or call the Progressive Pest Control hotline to retrieve their valid information. 
2.	User provides an invalid credit card. User must be allowed to reenter no more than 3 times. User will be notified that payment processing was unsuccessful. User must call the Progressive Pest Control hotline to pay over the phone or mail in a check. 
3.	System verifies the user is down and is unable to retrieve login or payment information
a.	User’s device isn’t connected to the network. Notify the user and ask to connect to the network and retry. 
b.	Progressive Pest Control system is down. Notify the user and ask them to call Progressive Pest Control hotline, retry at a later time, or mail in a check. Provide a report button that sends Progressive Pest Control administrator, who will reach out via text / phone call / email for troubleshooting. 
Postconditions: 
1.	User’s bill will be updated as completed and paid. Invoice will be marked as paid and removed from client’s payment portal.

- Use case summary: 
- Use case #A1-0000, describes the systems ability to allow the user to pay online via the Progressive Pest Control payment portal. The user is paying an invoice for a completed PPC job. Outlined are several preconditions, alternate paths, and postconditions. The actor, needs to be an active PPC client and have a registered or register for an account. Along with a valid account, the user needs a valid credit card to be able to input their information have the system verify it and successfully pay their invoice.  

Register client for PPC client portal: 
#A1-0001: Actor: PPC client (website user): Goal: User registers for the PPC client portal and account creation. 
Preconditions: User can only register if they are an existing Progressive Pest Control account #. 
1.	User must provide a valid Progressive Pest Control account #
2.	User must create a valid username.
3.	User must create a valid password. 
4.	User must provide valid personal information. (First/last name, address, phone number, email address)
5.	User must select a security question from the list provided and enter their answer.
6.	If system validates the users account # and provided information valid, PPC client portal account created, and email confirmation sent to users email address. 
Alternate Path: 
1.	User doesn’t provide a valid username. User will be notified of the invalid character usage in username and be prompted to reenter a new username. 
2.	User provides an invalid password. User will be notified of the invalid password and provided the valid password format and be prompted to reenter a new password. 
3.	User fails to provide personal information. User will be notified of missing information. 
4.	User fails to provide select security question or provide security answer, User will be notified of missing information. 
5.	System verifies the user is down and is unable to retrieve user registration information.
a.	User’s device isn’t connected to the network. Notify the user and ask to connect to the network and retry. 
b.	Progressive Pest Control system is down. Notify the user and ask them to call Progressive Pest Control hotline, retry at a later time, or mail in a check. Provide a report button that sends Progressive Pest Control administrator, who will reach out via text / phone call / email for troubleshooting. 
Postconditions: 
1.	User’s PPC client portal is created, and user can access account via successful login. 

- Use case summary: 
Use case #A1-0001, allows a PPC client with a valid account # to create a client portal account via the online PPC website. The user needs to create valid username and password, provide various accounts of personal information and security questions/answers. After system validation, account will be created, email confirmation sent, and user will be able to login. 

- Use case diagram:
 
![image](https://user-images.githubusercontent.com/89869300/229366373-75e0c6b6-d403-46a0-8cb1-ad09bd5ffb70.png)

- Interview: 
- We held 3 60 minute long interviews with Patrick Van Tiem 
- During the first interview, we spent 60 minutes allowing Patrick to talk to us. 
- Through the first interview, we learned about the day to day operations of PPC, the current system that PPC operates on, and surface level needs of the new website Patrick wants developed. 
- During the second interview, we began to define requirements for the customer and employee portals. 
- During the third interview, we did a mock website layout and went over each of the individual website pages and what information shall be displayed. 




