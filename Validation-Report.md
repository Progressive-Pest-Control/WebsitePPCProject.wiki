## Requirements Validation Definition
- Confirmation that requirements (individually and as a set) define the right system as intended by the stakeholders. 
## How, Why, When? 
- The purpose of the Validation Process is to provide objective evidence that the services provided by a system when in use comply with stakeholders' requirements, achieving its intended use in its intended operational environment. 
- Plan Validation: 1.) Prepare a validation plan. 2.) Conduct validation to demonstrate conformance of services to stakeholder requirements.
- Requirements validation is subject to approval by the project authority and key stakeholders. This process is invoked during the Stakeholders Requirements Definition Process to confirm that the requirements properly reflect the stakeholder needs and to establish validation criteria, i.e. that we have the right requirements.
System validation confirms that the system, as built, satisfies stakeholder stated needs and requirements, that it is the right system. Requirements traceability should be maintained, and may be documented in a Requirements Traceability Matrix (RTM).
- A group of reviewers is assigned a brief to look for errors, mistaken assumptions, lack of clarity, and deviation from standard practice. 
- One representative of the customer should be included.
- Form of checklists
- Review the completion of the system definition document, the system specification document, the baseline specification for a new release. 
## Reviews and Inspections
- Validating requirements allows teams to build a correct solution that meets the stated business
objectives. 
- Requirements validation activities attempt to ensure that:
1.) The software requirements accurately describe the intended system capabilities and properties that will satisfy the various stakeholders’ needs.
2.) The software requirements are correctly derived from the business requirements, system requirements, business rules, and other sources.
3.) The requirements are complete, feasible, and verifiable.
4.) All requirements are necessary, and the entire set is sufficient to meet the business objectives.
5.) All requirements representations are consistent with each other.
6.) The requirements provide an adequate basis to proceed with design and construction.
- Reviewing Requirements:
1.) A peer deskcheck, in which you ask one colleague to look over your work product.
2.) A passaround, in which you invite several colleagues to examine a deliverable concurrently.
3.) A walkthrough, during which the author describes a deliverable and solicits comments on it.
- Informal reviews
- Formal peer reviews
- Inspection - highest leverage software quality techniques available. 
- Any software product can be inspected, including requirements, design documents, source code, test documentation, and project plans. 
- Inspection is a well-defined multistage process. 
- Small team of participants who carefully examine a work product for defects and improvement opportunities. 
- Inspections serve as a quality gate through which project deliverables must pass before they are baselined. 
## Prototyping to Validate Requirements
- Validate interpretation of the software requirements. 
- Prototypes are easy to interpret the software engineers assumptions and give useful feedback on why they are wrong. 
- Cost can be easily justified if done right.
- Early prototypes contain aspects of the final solution. 
- Prototypes may be evolutionary as opposed to throwaway.
- Allow the user to experience some aspects of what a system based on the requirements would be like. 
- Proof-of-concept prototypes can demonstrate that the requirements are feasible. Evolutionary prototypes allow the users to see how the requirements would work when they are implemented, to validate that the result is what they expect. Additional levels of sophistication in prototypes, such as simulations, allow more precise validation of the requirements; however, building more sophisticated prototypes will also take more time.
## Acceptance Test Design 
-  Focus on testing the normal flows of the use cases and their corresponding exceptions, devoting less attention to the less frequently used alternative flows.
Ken Pugh (2011) offers a wealth of guidance for writing requirements-based acceptance tests.
- the acceptance tests on an agile project should cover all success and failure scenarios. 
- Specific high-priority functionality that must be present and operating properly before the product could be accepted and used. (Other planned functionality could perhaps be delivered later, or capabilities that aren’t working quite right could be fixed without delaying an initial release.)
- Essential nonfunctional criteria or quality metrics that must be satisfied. (Certain quality attributes must be at least minimally satisfied, although usability improvements, cosmetics, and performance tuning could be deferred. The product might have to meet quality metrics such as a certain minimum duration of operational usage without experiencing a failure.)
- Remaining open issues and defects. (You might stipulate that no defects exceeding a
particular severity level remain open against high-priority requirements, although minor bugs could still be present.)
- Specific legal, regulatory, or contractual conditions. (These must be fully satisfied before the product is considered acceptable.)
- Supporting transition, infrastructure , or other project (not product) requirements. (Perhaps training materials must be available and data conversions completed before the solution can be released.)
- Automate the execution of acceptance tests whenever possible. This makes it easier to repeat the tests when changes are made and functionality is added in future iterations or releases. Acceptance tests must also address nonfunctional requirements. They should ensure that performance goals are achieved, that the system complies with usability standards, and that security expectations are fulfilled.
- Planning how to verify each requirement. 
- Designing acceptance tests does this for how end users typically conduct business using the system. 
- Analyze and decompose. 
- Express quantitatively. 
### Alphas & Betas Planned 
- Alpha testing helps you validate the quality of your software, beta testing allows you to obtain real world feedback, ensuring your product is ready for the consumer market. 
- Alpha Testing: 
- In the first phase, developers, performing white box testing, catch bugs or issues using specific debugging tools or software. 
- In the second phase, the QA team performs black box testing and examines the applications overall functionality. 
- Entry criteria: 
- Business requirements or software specifications documentation
- Test cases for all requirements
- Testing environment setup
- QA build ready for execution
- No urgent bugs present
- A test management tool to upload test cases and log issues
- Testing team with decent knowledge of the software
- Exit criteria: 
- All planned test cases have been performed and passed.
- All critical issues have been resolved.
- No additional features are to be added.
- A test summary report is ready to be delivered.
- Beta: 
- Traditional beta testing: Here, the app is released to a target audience that provides feedback to the developing team.
- Technical beta testing: The app is available to the organization’s internal employees or technical staff. They further provide their opinions and suggestions for development.
- Public beta testing: The team releases the application through online channels to the public. Changes and improvements to the product are made as a result of customer input and data.
- Focused beta testing: Here, the software is made available to a select number of users, who provide feedback and suggestions on testing specific features.
- Post-release beta testing: The entire application is released to the consumer market for purchase. Any feedback or data collected is further used to improve future releases.
- Entry criteria: 
- Positive results from alpha testing.
- Environment ready to release applications in public.
- Beta sites are ready for installation.
- A tool to collect feedback and suggestions
- Exit criteria: 
- All kinds of bugs (major and minor) have been fixed.
- A report of all critical bugs has been created.
- Feedback reports from the target users are ready.
- All the raised issues have been notified to developers.
### Operational Acceptance Testing Plan
- OAT is used to conduct operational readiness of a product, service, or system as part of a quality management system. 
- OAT is common type of non-functional software testing, used mainly in software development and software maintenance projects. 
- OAT includes: 
- Component Testing
-Failover (Within the same data centre)
- Component fail-over
- Network fail-over
- Functional Stability
- Accessibility
- Conversion
- Stability
- Usability
- IT Service Management (Supportability)
- Monitoring and Alerts (to ensure proper alerts are configured in the system if something goes wrong)
- Portability
- Compatibility
- Interoperability
- Installation and Backout
- Localization
- Recovery (across data centres)
- Application/system recovery
- Data recovery
- Reliability
- Backup and Restoration (Recovery)
- Disaster Recovery
- Maintainability
- Performance, Stress and Volume,
- Procedures (Operability) and Supporting Documentation (Supportability)
- Security and Penetration
- OAT approach follows these steps: 
- Design the system
- Assess the design
- Build the system
- Confirm if built to design
- Evaluate the system addresses business functional requirements
- Assess the system for compliance with non-functional requirements
- Deploy the system
- Assess operability and supportability of the system.

# PPC Validation Report
- Describe how the requirements engineering process supports the validation of behavioral requirements:
- As mentioned, validation is the process of confirming that the documented requirements match their stakeholders needs, whether the right requirements have been specified. The third step in the requirements engineering process is verification and validation. This step in the process ensures the software is implementing the right functions. Requirements must go through the validation stage, otherwise there is the potential for time-consuming and expensive reworks. 
## Group Review
- During the validation phase the group that was present was Patrick Van Tiem, owner of Progressive Pest Control and majority stakeholder, the developer, Spence Van Tiem, Blake Van Tiem, who is a Progressive Pest Control employee and will be a user of the system, and a Progressive Pest Control customer who is a friend and has been with the company for over 20 years. The composition of the group includes the majority stakeholder Patrick who is paying for the system to be implemented and has the end say in validating all of the requirements. The developer, myself to conduct a successful review and provide technical specification, documentation, and input when needed, and the two main users, an employee/customer who will be using the system on a day to day basis. 
## Notes from Validation Review:
- HTML and CSS code for compliance with the W3C standards.
- HTML validator
- CSS validator 
- Individual page validation, home page, contact us page, menu, about us, estimate page, bug page, at home diagnostic page. 
- Employee portal
- Hours log
- Schedule 
- Benefits 
- Job descriptions 
- Client job information 
- Client job notes 
- GPS? 
- Client portal 
- Payment 
- Scheduler
- Job descriptions 
- Job log
- Job information 
- Notes
- Client information
## Prototyping
- No prototype has been developed but the review team outlined the website prototype for both the alpha and beta stages and will look to roll that out when applicable. 
## ABET
- Public health & safety factors to be included in website:
- Try pest prevention first:
- Remove sources of food, water and shelter.
- Store food in sealed plastic or glass containers. Garbage containing food scraps should be placed in tightly covered trash cans. Remove garbage regularly from your home.
- Fix leaky plumbing and don't let water accumulate anywhere in the home. Don't let water collect in trays under your house plants or refrigerator. Don't leave pet food and water out overnight.
- Clutter provides places for pests to breed and hide and makes it hard to get rid of them. Get rid of things like stacks of newspapers, magazines, or cardboard.
- Close off places where pests can enter and hide. For example, caulk cracks and crevices around cabinets or baseboards. Use steel wool to fill spaces around pipes. Cover any holes with wire mesh.
- Learn about the pests you have and options to control them.
- Check for pests in packages or boxes before carrying them into your home.
- Keep pets and children away from areas where pesticides have been applied.
- After preventive steps have been taken, you can use baits as a first line of chemical defense against insects or rodents.
- These are often effective and can be used with low risk of exposure to the pesticide, as long as they are kept out of the reach of children and pets.
- Other relatively low-risk pesticides are available for some pests. Consult your local cooperative extension service office for recommendations suitable for your area.
- Pesticides not contained in baits or traps should generally only be applied to targeted locations, not sprayed over the whole room.
- Use fogging devices only when absolutely necessary.
- Always read and follow the pesticide label's instructions and safety warnings.
- Use ready-to-use products (i.e., no mixing needed) whenever possible.
- If you hire any outside persons to help control pests, ask them to find and correct the source of the problem before applying pesticides.
- For example, you might have to repair a leaky toilet to remove a water source.
- Ask them to use baits and crack and crevice treatments when feasible.
- Only apply chemicals approved for use in homes.
- The label will list where the chemical may be used.
- Write down the name and EPA registration number of any chemical used by someone you hire. You will need this information if you decide to look up more information on the pesticide.
- The pest control operator should be able to provide information about the chemical, such as the material safety data sheet.
- dispose of leftovers
- Don't use outdoor chemicals indoors
- twice as much is not better
- don't transfer pesticides to other containers 




