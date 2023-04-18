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
 

