# Weekly Reports

This page collects Team 25's weekly progress reports for the fall 2026 semester, from Week 5 to Week 14. Each report covers what the team got done since the last meeting, questions for our professor and for TE Connectivity (with the sponsor's answers where we have them), the plan for the next week, and what each member worked on, with approximate hours. The reports are listed in order, so you can follow how the project moved from the original troubleshooting assistant to the OCR and semantic anchor modules.

## Week 5: Sep 30, 2026

### 1. Team progress since last meeting

- Met with Sponsor again to go over project slide deck and gain clarification on what the scope of the project is/will be.
- Worked on roadmap
- Did outside research for familiarizing ourselves with the manufacturing process
- Organized weekly meeting times with the sponsor as well as the team

### 2. Problems/questions for discussion

**Questions for Professor:**

- What exactly should we include in our Initial Presentation (10/13)?
  - Do we have any examples of what the initial presentation should look like?
- What are we actually expected to complete this semester?
  - The example roadmap seemed very development-oriented, but is that how it is meant to be?

**Questions for sponsor:**

- Ask if use of GitHub wiki for project documentation is permitted?
- How much of the data exists in a database?
  - Will we have to convert any physical/book data to digital?
- How can we access the previous teams' work?
- What does “expert-level” feedback entail/mean?
- Rate performance of LLM or machine failure diagnosis?
  - If so, do we determine the metrics, or do they have any suggested metrics they want us to use for evaluation.

### 3. Plan for next week

- Ask the relevant questions to the sponsor in our meeting next week and make sure we understand what exactly they are asking from us
- Starting a draft for paper 1
  - Begin to research software development methodologies
- Familiarizing ourselves with the previous team’s work that we will be referencing/building on

### 4. Individual contributions and plans

**Kaike:**

- Attended meetings with sponsor, team, and professor
- Facilitated communication as team manager
- Researched manufacturing processes to familiarize myself with company practices
- Worked on project Roadmap and weekly report
- Hours worked: 4

**Anderson:**

- Contributed to roadmap creation
- Attended meetings with group and sponsor as well as familiarized myself with project requirements.

**Divya:**

- Attended meetings with team, sponsor, and professor
- Went over project overview slides from sponsor
- Researched basic manufacturing terminology to refresh my knowledge from internships
- Started researching unfamiliar methodologies (kanban, waterfall)
- Worked on project Roadmap (Phase 1), and Weekly Report
- Worked: 5 hours

**Abhinav:**

- Read the project description and the introductory slides provided by the sponsor
- Attended meetings with team, professor, and sponsor
- Started research into different software development methodologies and contributed to the weekly report
- Worked 4 hours

**Meghana:**

- Attended meeting with sponsor, professor and team
- Started research on project description, scope, and terminology.
- Worked on the road map and weekly report along with team
- Hours worked: 4

## Week 6: Oct 7, 2026

### 1. Team progress since last meeting

- Met with Sponsor and clarified some questions we had from previous meetings
- Polished Roadmap
- Created GitHub
- Organized presentation

### 2. Problems/questions for discussion

**Questions for Professor:**

- Where should we submit our Paper #1?

### 3. Plan for next week

- Familiarize ourselves with the different Speech-to-Text options available and decide which we might use
- Review our drafts for paper 1 and make corrections
- Do Research on
  - LLM validation steps
  - Voice-to-text feature and ways to implement it (with lots of background noise)
  - General errors that can occur in die stamping and more on die stamping parts/procedure
- Familiarizing ourselves with the previous team’s work that we will be referencing/building on

### 4. Individual contributions and plans

**Kaike:**

- Attended meetings with sponsor, team, and professor
- Researched stamping die maintenance and repair, and some voice to text techniques
- Worked on project roadmap and creation of github
- Started working on draft and presentation
- Hours worked: 8

**Anderson:**

- Contributed to roadmap creation
- Attended meetings with group and sponsor as well as familiarized myself with project requirements.
- Researched noise cancelation techniques for audio to text.
- Hours worked: 6

**Divya:**

- Attended meetings with team, sponsor, and professor
- Began work on Paper 1
- Started researching different speech-to-text options
- Worked on project Roadmap and Weekly Report
- Worked: 8 hours

**Abhinav:**

- Attended meetings with team, professor, and sponsor
- Continued research into software development methodologies and started rough draft of paper 1
- Worked 4 hours

**Meghana:**

- Attended meeting with sponsor, professor and team
- Started research on voice to text techniques and ways to validate LLM
- Worked on the road map,weekly report and strated working on presentation along with team
- Hours worked: 6

## Week 7: Oct 14, 2026

### 1. Team progress since last meeting

- Met with sponsor and received a new project: turning parts of an existing proof-of-concept (POC) tool into reusable, API-callable modules.
- Followed up with TE contact (Alyf) to clarify the project’s requirements, deliverables, and scope.
- Created a first draft of the new project roadmap.
- Updated our proposal presentation to reflect the new project.

### 2. Problems/questions for discussion

**Questions for Professor:**

- When is the review of the other team’s presentation due? Our presentation is due Friday, which is also when the review is due.

**Questions discussed with the sponsor:**

- **Is there a specific deliverable for this semester?**
  - Yes: modularized, API-callable versions of the highest-priority POC components, starting with OCR and semantic anchoring.
  - Each module will have defined inputs and configuration parameters so future applications can reuse it.
  - The full application should follow next semester.
- **Is there a specific tech stack in mind? AWS was mentioned, but we weren’t sure if it was required.**
  - No stack is prescribed. We choose and justify our own.
  - It should be mature, flexible enough to restructure, and able to offload compute-heavy tasks to the cloud. AWS fits these criteria.
- **Where should we start, other than reviewing the POC code?**
  - Research best practices for modular service design.
  - Decide how each module will be exposed: as an API endpoint, a container, or a serverless function.
  - Then modularize the priority components one at a time.

### 3. Plan for next week

- Finalize and submit the proposal presentation on Friday.
- Review the other team’s presentation.
- Begin Phase 1 of the roadmap:
  - Review the POC codebase and map its components and dependencies.
  - Research best practices for modular service design.
  - Define a standard “module contract”: inputs, configuration parameters, outputs and versioning.
  - Collect sample BOMs to use as test data.

### 4. Individual contributions and plans

**Kaike:**

- Attended meetings with sponsor, team, and professor
- Finished Paper 1 and started working on my part of the new presentation
- Researched Automatic Speech Recognition (ASR) techniques, including OpenAI Whisper, to evaluate methods for converting engineers' verbal machine failure descriptions into digital text records.
- Started to familiarize myself with the new project requirements and plan
- Hours worked: 8

**Anderson:**

- Researched AI validation techniques for our troubleshooting module, including Human-in-the-Loop, LLM-as-a-Judge, RAG validation, semantic similarity, and rule-based validation, along with tools such as Evidently AI, Label Studio, and Arize. Evaluated the advantages, limitations, and applicability of each approach while reviewing NIST AI Risk Management Framework guidelines to determine how to ensure accurate, reliable, and safe AI-generated recommendations.
- Attended meetings with group and sponsor as well as familiarized myself with project requirements.
- Started looking in to new sponsor project requirements
- Hours worked: 7

**Divya:**

- Attended meetings with the team and sponsor
- Completed Paper 1.
- Researched the original project’s topics (stamping die maintenance, speech-to-text options, and LLM validation techniques).
- Reviewed the sponsor’s new project materials to identify the objectives, requirements, and open questions.
- Corresponded with our TE contact (Alyf) to clarify the new project’s deliverable, tech stack and starting point. Details are in Section 2.
- Drafted the new roadmap and proposal presentation so each team member could start on their part.
- Wrote the weekly report.
- Hours worked: 11

**Abhinav:**

- Attended meetings with team, professor, and sponsor
- Completed paper 1 draft and working on reviewing draft
- Contributed to the weekly report
- Researched methods of processing audio prior to change in project deliverables
- Worked 6 hours

**Meghana:**

- Attended meeting with sponsor, professor and team
- Completed Paper 1 draft and started working on new presentation and reviewing paper 1
- Worked on the road map and weekly report (after the project was altered).
- Researched ways to implement speech to text and found AWS transcribe to be a good device (has in built noise cancelation as well).
- Looked into the die stamping process and found maintenance issues that generally arise in individual components.  Lastly, investigated validation methods and wanted to propose using an agent with a human in the loop towards the end.
- Hours worked: 8

## Week 8: Oct 21, 2026

### 1. Team progress since last meeting

- Met with sponsor to clarify questions below
- Completed Phase 1 work
- Completed a foundational roadmap
- Completed proposal presentation

### 2. Problems/questions for discussion

**Questions for Professor:**

- Should we revise our paper one so that it is about our new project?

**Questions discussed with the sponsor:**

- **Is our work this year still going to be for the TE AI Cup?**
  - **Yes**
- **Are there any other BOM PDF’s available for us to reference/use for testing?**
  - **Sent those now**
- **Are there any specific requirements or limitations regarding cloud services?**
  - **Standard EC2 services**
- **Would we be permitted to use AI development tools, such as ChatGPT or GitHub Copilot, to help analyze, understand, and modularize the existing POC codebase? Are there any restrictions regarding sharing proprietary code with these tools?**
  - **BOMs is the sensitive material, try to keep it out of the models**

### 3. Plan for next week

- Finalize and submit Paper 1
- Begin Phase 2 of the roadmap:
  - Research and compare module wrappers, including REST APIs, Docker containers, and serverless functions
  - Evaluate which technologies best support reusable, independent modules and future cloud deployment
  - Test selected technologies by creating a simple prototype module.
  - Establish guidelines for module dependencies, configuration, testing, and CI/CD integration.

### 4. Individual contributions and plans

**Kaike:**

- Attended meetings with sponsor, team, and professor
- Completed my section of the presentation
- Reviewed draft and other presentations
- Started using my draft review to edit my paper
- Worked on weekly report and roadmap
- Completed phase 1 work, including reviewing the POC codebase, analyzing the OCR components and their dependencies, research stateless services for modular design
- Hours worked: 10

**Anderson:**

- I successfully deployed the POC codebase to GitHub
- Attended meetings with sponsor, team, and professor
- I worked on roadmap Phase 1
- Reviewed POC codebase
- Researched our technical approach and made slides about it
- Made presentation about our technical approach for video
- Hours worked: 9

**Divya:**

- Attended meetings with the team and sponsor
- Worked on finalizing the proposal presentation. Redesigned the team and sponsor slides, and presented the Team, Sponsor and Project Introduction section.
- Worked on the project roadmap for the new scope.
- Answered the peer review questions on our presentation (how we’ll verify results match the original POC, and the challenges of running it across machines).
- Reviewed the proof-of-concept package from TE (code, documentation, database and install scripts) to understand its architecture and data.
  - created initial component map.
- Identified candidate modules in the POC code:
  - PDF table extraction/OCR
  - Schema inference
  - Excel import
  - BOM validation
  - Configuration comparison
- Hours worked: 10

**Abhinav:**

- Attended meetings with team, professor, and sponsor
- Reviewed feedback on paper 1 and made edits
- Contributed to the weekly report
- Contributed to group presentation conclusion
- Wrote questions on other presentations and evaluated their strengths/weaknesses
- Worked on phase 1 of the project
- Worked 9 hours

**Meghana:**

- Attended meeting with sponsor, professor and team
- Completed Presentation 1 (worked on what the sponsor project currently does and what our problem statement is) and the presentations reviews for other teams along with feedback for paper 1.
- Looked at feedback from paper 1 and started making changes.
- Worked on weekly report (after the project was altered).
- Researched the project by looking into the code and understanding what they have finished and how they except us to modularize and deploy their ideas.
- Hours worked: 8

## Week 9: Oct 28, 2026

### 1. Team progress since last meeting

- Met with sponsor to clarify questions below
- Completed Phase 2 work
- Started Kanban board using GitHub issues
- Created beginner CI/CD workflow using GitHub actions
- Started OCR module work
- Identified which topic each member would work on for paper 2

### 2. Problems/questions for discussion

**Questions for Professor:**

- For paper 2, should we approach the issues as hypothetical scenarios? A lot of the issues in the commercialization category are difficult to or do not apply to our project because it involves creating something that is intended to only be used internally at the company.

**Questions discussed with the sponsor:**

- For the OCR module, do you want us to include table detection and text extraction together, or should we focus strictly on text recognition?
  - Focus on extraction as that was the Achilles' heel; there were some semantic issues with it.
- Can you clarify exactly what you consider semantic anchoring? We identified header interpretation, row filtering, and source-location tracking in the POC. Are those the main functions you want included?
  - The answer got lost in his explanation; we are going to send a message and ask for more clarification. Should start recording sponsor meetings.

### 3. Plan for next week

- Prepare draft for Paper 2.
- Continue setting up and testing the existing POC application, documenting any issues or dependencies encountered.
- Finalize the OCR module's inputs, outputs, and configuration parameters.
- Continue identifying and isolating existing OCR functions to begin developing the standalone OCR module.
- Review and finalize the GitHub Actions CI workflow, and expand automated testing using synthetic test data.
- Begin defining the semantic anchor module's interface to ensure compatibility with the OCR module.

### 4. Individual contributions and plans

**Kaike:**

- Attended team and sponsor meetings. Prepared questions for the sponsor meeting.
- Created and organized the GitHub Kanban board to track project tasks and progress.
- Created 10 GitHub issues covering CI/CD, POC setup, OCR development, semantic anchoring, and testing.
- Reviewed and improved the GitHub Actions CI workflow, including automatic Python syntax checks, linting, and unit testing.
- Added synthetic unit tests and verified that the updated CI checks passed.
- Continued reviewing the POC codebase to understand the OCR extraction workflow and how its functions can be separated into reusable modules.
- Worked on the weekly report and started paper 2
- Hours worked: 10

**Anderson:**

- Attended meetings with sponsor, team, and professor
- I revised and polished my paper 1
- I coordinated with the team and what topics we would do for paper 2
- Identified files that involve OCR and classified what inputs and outputs it would take as a function.
- Created our beginner CI/CD workflow with GitHub actions
- Hours worked: 8

**Divya:**

- Attended meetings with the team and sponsor
- Revised Paper 1 and began drafting Paper 2.
- Presented Component plan to sponsor and clarified questions
- Dove deeper into POC code to extract what functions exactly we will be rebuilding
- Hours worked: 10

**Abhinav:**

- Attended meetings with team, professor, and sponsor
- Completed paper 1 and worked on Paper 2 draft
- Coordinated with group on topic for paper 2 (Commercialization)
- Contributed to the weekly report
- Contributed to phases 1 and 2 of project
- Looked at current OCR code and researched possible improvements that can be made
- Reviewed the sample BOM documents provided
- Worked 9 hours

**Meghana:**

- Attended meeting with sponsor, professor and team
- Completed Paper 1 and started working on Paper 2 draft (topic: privacy and confidentiality)
- Worked on weekly report.
- Ran the existing POC locally to understand its workflow and components/input fields. Used Docker Compose to create and run a local container from the Docker image provided by TE. Also researched and reviewed the sample BOM documents provided.
- Hours worked: 9

## Week 10: Nov 4th, 2026

### 1. Team progress since last meeting

- Met with sponsor to clarify questions below
- Finished OCR module base functionality and created a module contract
- Started creating tests for the module
- Created and assigned tasks for upcoming work

### 2. Problems/questions for discussion

**Questions for Professor:**

- What would presentation 2 need?

**Questions discussed with the sponsor:**

- Were you able to check on us getting AWS access through TE? If we aren't, how do you recommend we move forward with deploying to the cloud?
  - For the TE one we'll be doing the testing once we have a tested pipeline and modules. Ideally we would have you guys experiment on our AWS from the get go but there are lots of IT hurdles we'll have to go through to get you guys the access. For now we can do testing on your own private cloud services or the school's, any avenue that will hold the privacy terms like how a private github will.
- When you mentioned that the OCR is too hardcoded, were you referring mainly to its document-layout assumptions, recognition settings, or the fixed column and part-number rules?
  - Document layout assumptions
- Should the OCR module work with completely different document layouts without changing its code, or will it primarily process variations of TE's existing BOM formats?
  - It would be very nice and it's very suggestive as to what the structure is. If we can get a component that can handle anything thrown at it then that would be amazing. But it seems like a stretch goal
- Should the OCR module be completely independent of BOM terminology, with semantic anchoring handling the interpretation afterward?
  - Yeah, it decouples that little part.
- For our first deliverable, would you prefer a standalone Python module that can be called independently, or an API-accessible service?
  - Setting it up as a service would be nicer or generating the black box diagram or a wrapper with those details. Would like a more detailed diagram for the module that shows inputs and outputs.

### 3. Plan for next week

- Reviews for Paper 2.
- Continue setting up and testing the existing POC application, documenting any issues or dependencies encountered.
- Create Progress Presentation
- Begin to set up AWS for OCR module
- Begin defining the semantic anchor module's interface to ensure compatibility with the OCR module.

### 4. Individual contributions and plans

**Kaike:**

- Attended team and sponsor meetings. Prepared questions for the sponsor meeting.
- Updated Kanban tasks and got my tasks assigned
- Completed paper 2 draft
- Reviewed the new OCR module implementation on the feat/functions branch, examining its architecture, configuration parameters, API wrapper, and structured output format.
- Worked on updating the OCR module contract to document its inputs, outputs, configurable settings, API endpoints, and remaining limitations for sponsor feedback.
- Hours worked: 9

**Anderson:**

- Attended meetings with sponsor, team, and professor
- Completed paper 2 draft
- Worked as a team to create and assign Kanban tasks
- Started drafting potential semantic anchoring module contract
- Looking into improving parts of OCR
- Started attempting to deploy OCR module initial version on AWS
- Worked on updating the OCR module contract to document its inputs, outputs, configurable settings, API endpoints, and remaining limitations for sponsor feedback.
- Hours worked: 8

**Divya:**

- Completed Paper 2
- Extracted OCR functionality into organized python code and created a base module to later deploy to AWS
- Hours worked: 8

**Abhinav:**

- Attended meetings with team, professor, and sponsor
- Completed paper 2 draft completed peer review
- Created offline test cases for the original code
- Contributed to the weekly report
- Worked as a team to create and assign kanban tasks
- Worked 8 hours

**Meghana:**

- Attended meeting with sponsor
- Completed Paper 2 draft (topic: privacy and confidentiality)
- Worked on weekly report and updated the kanban board with new tasks.
- Tested the existing POC locally with sample BOMs and identified issues with the BOM data extraction and column mapping during testing.
- Hours worked: 9

## Week 11: Nov 11th, 2026

### 1. Team progress since last meeting

- Sponsor was not available to meet
- Planned finish for OCR module deployment (by 11/16)
  - Moved back from original timeline as progress report and paper took more time than expected

### 2. Problems/questions for discussion

**Questions for Sponsor:**

- **OCR Module Architecture:** Does the black-box diagram accurately represent your expectations for the OCR module? Are there any inputs, outputs, or configuration options you would like us to add or change?
- **Document Layout Support:** If supporting every possible document layout is not achievable, which types of BOM layouts should we prioritize for the first release? Are there specific formats or variations we should focus on?
- **Extraction Accuracy:** What level of extraction accuracy would you consider acceptable? Should we prioritize text recognition accuracy, correct table structure (rows and columns), or both equally?
- **Table Layout Selection:** Our OCR module currently detects and returns multiple possible table layouts. Should the OCR module be responsible for selecting the most accurate layout, or should that decision be handled by the Semantic Anchor module?
- **Semantic Anchor Integration:** Is passing structured JSON between OCR and Semantic Anchor sufficient for the intended architecture, or would you prefer the modules to communicate directly through separate APIs?
- **AWS Deployment:** While we wait for TE-provided AWS access, would deploying the standalone OCR module, including its source code and model files, to a personal or university AWS account be permitted for testing, assuming no proprietary BOM documents are uploaded?
- **Development Roadmap and Deliverables:** As we continue improving OCR accuracy, developing and integrating Semantic Anchor, and working toward AWS deployment, how would you like us to structure our development milestones and deliverables? Following your recent suggestion to begin sharing tangible deliverables, what specific results would you like to see from us, and would you prefer weekly submissions or a milestone-based schedule outlining our planned progress and completed work?

### 3. Plan for next week

- Work to deploy OCR module by next sponsor meeting

### 4. Individual contributions and plans

**Kaike:**

- Attended meetings with the team and prepared questions for sponsor.
- Completed paper 2 review.
- Worked on the testing, CI/CD, and AWS deployment sections of our team presentation.
- Reviewed existing testing progress and GitHub Actions workflows across team branches.
- Tested the standalone OCR module locally using Docker and multiple BOM PDFs.
- Set up a private AWS ECR repository and successfully pushed a test container image.
- Continued researching and planning AWS EC2 deployment for the OCR module.
- Hours worked: 9

**Anderson:**

- Attended meetings with team, and professor
- Started revising paper 2 final
- Worked on presentation planning with team and recorded my part
- Created Kanban task to containerize OCR module
- Containerized and tested OCR module making sure image was as lightweight as possible and ready for cloud deployment
- Added the pretrained models from POC into the OCR module
- Started attempting to deploy OCR module initial version on AWS
- Hours worked: 12

**Divya:**

- Created black-box diagram for OCR module
- Contributed to weekly report
- Worked on progress report (OCR section)
- Submitted Paper 2 Review and began Paper 2 final draft
- Worked to make plan to finish OCR module
- Hours worked: 9

**Abhinav:**

- Attended meetings with team and professor
- Worked on revised draft for paper 2
- Made the conclusion and next steps section for presentation 2
- Made the final uploaded video for presentation 2
- Contributed to the weekly report
- Looked into running the original application on my personal computer
- Worked 9 hours

**Meghana:**

- Attended meeting with sponsor
- Completed Paper 2 final and started working on paper 3 draft
- Tested the application with different BOM PDF’s and identified where extraction and mapping failed.
- Followed the sponsors suggestions and modified the extraction, validation and comparison logic.
- Hours worked: 9

## Week 12: Nov 18th, 2026

### 1. Team progress since last meeting

- Met with sponsor and team
- Sponsor answered questions
- Tested deployment of OCR module on AWS

### 2. Problems/questions for discussion

**Questions for Professor:**

- Should we move forward with writing our documentation of GitHub Wiki? If not what other options do we have
  - Our repo is private, so is there a way for us to share our documentation if we did write it there?
- For the documentation, how should we work with the fact that we will finish the semantic anchoring module over the next couple weeks and not by the end of this week (when the draft is due)?
- Does UConn have AWS accounts that we would be able to use? The sponsor mentioned that there was something like that we should use for our AWS deployments

**Questions for Sponsor:**

- **OCR Module Architecture:** Does the black-box diagram accurately represent your expectations for the OCR module? Are there any inputs, outputs, or configuration options you would like us to add or change?
  - Once we say OCR, we could keep it at threshold as a global one, but if we can kind of expand into a bit more something that we can look at and this metric here says that maybe the lines are. Tying that one number to the qualitative thing that us as humans can piece it back together. Need a bit more expanded definition that we can tweak in the backend.
- **Document Layout Support:** If supporting every possible document layout is not achievable, which types of BOM layouts should we prioritize for the first release? Are there specific formats or variations we should focus on?
  - Ideally there would be a flexible interpretation of the bom, the size of it and the placement would kind of switch. Pulling up the examples now. Certain sections are empty, and their columns cover more space. If we have a way to identify the columns or rows depending on the orientation of the document that holds the crucial information. Each BOM has those numbers, part number quantity, and component, and there would be a cross section or list. Finding that one will give you the key to everything.
- **Extraction Accuracy:** What level of extraction accuracy would you consider acceptable? Should we prioritize text recognition accuracy, correct table structure (rows and columns), or both equally?
  - Have a rubric that we can keep iterating, we can take the liberty to experiment a bit to get that last accuracy percentage. Used to have 82-90 and if we get a little more consistent than that would be good. It was missing. Edge cases can mess up the accuracy, like a part number that is in different locations or split around. Try to make a part number out of obsolete parts, pipeline would not use common sense and add it to the database.
- **Table Layout Selection:** Our OCR module currently detects and returns multiple possible table layouts. Should the OCR module be responsible for selecting the most accurate layout, or should that decision be handled by the Semantic Anchor module?
  - Determine the technique for this type of document., vs. Use a initial classification and then specialize it or use a generalized one. Semantic anchoring refers to the component fields question, it should understand that the part number deals with the moulding. It should have that pseudo common sense, it should look for those data points in a generalized way. Navigating those variables in the header naming is where semantic anchoring comes in.
- **Semantic Anchor Integration:** Is passing structured JSON between OCR and Semantic Anchor sufficient for the intended architecture, or would you prefer the modules to communicate directly through separate APIs?
  - Semantic anchoring goes through the llm so it should be segmented. We can keep the modules separate, for the sake of differences in operation and come back to that
- **AWS Deployment:** While we wait for TE-provided AWS access, would deploying the standalone OCR module, including its source code and model files, to a personal or university AWS account be permitted for testing, assuming no proprietary BOM documents are uploaded?
  - UConn account preferred
- **Development Roadmap and Deliverables:** As we continue improving OCR accuracy, developing and integrating Semantic Anchor, and working toward AWS deployment, how would you like us to structure our development milestones and deliverables? Following your recent suggestion to begin sharing tangible deliverables, what specific results would you like to see from us, and would you prefer weekly submissions or a milestone-based schedule outlining our planned progress and completed work?
  - Deliverable 1 is POC for the two modules. All the stuff in phase 2 is iterating on the next steps based on what worked in the poc.

### 3. Plan for next week

- Wrap up OCR module
- Start the semantic anchor module

### 4. Individual contributions and plans

**Kaike:**

- Attended meetings with the team and sponsor. Prepared questions for sponsor.
- Completed paper 2
- Started working on Paper 3
- Successfully uploaded the containerized OCR module to Amazon ECR and deployed it on EC2.
- Verified that the OCR API was running successfully using Docker health checks and the /health endpoint.
- Updated the Dockerfile to permanently address the permissions issue; rebuilding the updated image is still in progress.
- Demonstrated a working AWS deployment using a personal account as an initial proof of concept.
- Began transitioning deployment plans toward a UConn-managed AWS environment based on sponsor feedback.
- Hours worked: 9

**Anderson:**

- Attended meetings with team, sponsor, and professor
- Completed paper 2
- Started work on paper 3
- Set up UConn account for AWS testing and deployment
- Researching and planning AWS EC2 deployment for the OCR module.
- Created private AWS ECR repo
- Hours worked: 9

**Divya:**

- Updated black-box diagram for OCR module
- Contributed to weekly report
- Finished Final draft of Paper 2
- Submitted evaluation and comments for other teams’ presentations.
- Began writing code for semantic anchoring module
- Hours worked: 9

**Abhinav:**

- Attended meetings with sponsor and professor
- Completed and turned in paper 2
- Created a private repo for GitHub wiki
- Asked sponsor to provide original repo again for testing
- Ran the original application on my personal computer to confirm it works
- Tested with sample BOMs
- Looked at sematic anchoring code
- Contributed to the weekly report
- Worked 8 hours

**Meghana:**

- Attended meeting with team
- Completed Paper 2 review and started working on paper 2 final draft based on feedback received.
- Worked on presentation and explained the poc and component map
- Looked into BOM extraction issues and identified functions that could be causing this. Currently testing these functions and modifying test code. Looked into semantic anchoring code and how to modularize it.
- Hours worked: 9

## Week 13: Dec 2nd, 2026

### 1. Team progress since last meeting

- Met with sponsor and team
- Redeployed OCR module on UConn AWS accounts at sponsor’s request

### 2. Problems/questions for discussion

### 3. Plan for next week

- Wrap up and deploy semantic anchor module
- Create Final presentation and begin final pass of documentation

### 4. Individual contributions and plans

**Kaike:**

- Attended meetings with the team and sponsor
- Finished my portion of the documentation
- Started working on Paper 3 review
- Deployed the OCR module on UConn AWS accounts
- Demonstrated the working proof of concept in AWS deployment to the sponsor
- Started working on final presentation
- Working on redeploying the OCR module with the updated changes
- Hours worked: 8

**Anderson:**

- Attended meetings with team, sponsor, and professor
- Began working on Final Presentation.
- Began working on Paper 3 Review.
- Working on updating OCR module from changes made by Meghana
- Hours worked: 5

**Divya:**

- Attended meeting with sponsor.
- Updated sponsor on plan for end of this semester.
- Created a small progress update for sponsor.
- Worked on documentation draft.
- Began working on semantic anchoring module.
- Began working on Final Presentation.
- Began working on Paper 3 Review.
- Hours worked: 10

**Abhinav:**

- Edited the project documentation (Paper 3)
- Looked at sematic anchoring code
- Began working on final presentation
- Contributed to the weekly report
- Worked 3 hours

**Meghana:**

- Attended meeting with team
- Worked with team on project documentation (paper 3) and started looking into semantic anchoring module.
- Made 12 major improvements BOM extraction code.
- Improved OCR extraction by recovering incomplete component rows and issing production values along with more changes.
- Improved semantic anchoring logic by refining column identification and component validation along with more changes.
- Will start working on adding these changes to the current OCR module we have.
- Hours worked: 9

## Week 14: Dec 9th, 2026

### 1. Team progress since last meeting

- Met with sponsor and team
- Deployed Semantic Anchoring

### 2. Problems/questions for discussion

### 3. Plan for next week

- Complete final documentation and clean up repo for semester handoff

### 4. Individual contributions and plans

**Kaike:**

- Attended meetings with the team
- Finished my part of the presentation
- Finished paper 3 review
- Working on deploying the semantic anchoring module
- Working on redeploying the OCR module with the updated changes
- Hours worked: 9

**Anderson:**

- Attended meetings with team, sponsor, and professor
- Finished working on Final Presentation.
- Began working on Paper 3 Review.
- Added smoke tests for both the OCR and semantic anchoring modules confirming that they worked as intended on a basic level
- Wrote documentation on how to use said modules as well
- Helped make EC2 instance for semantic anchoring
- Hours worked: 11

**Divya:**

- Created semantic anchoring module.
- Worked on Final Presentation.
- Completed Paper 3 Review.
- Hours worked: 10

**Abhinav:**

- I attended a meeting with the professor and team
- Finished my portion of the final presentation
- Started work on finishing the final report (paper 3/documentation)
- Started work on comparing the output from the original application to the output of our finished modules
- Started work on end of semester assignments (team evaluations, presentation reviews)
- Contributed to the weekly report
- Worked 7 hours

**Meghana:**

- Attended meeting with team
- Worked with team on final presentation and worked on editing all the videos together. Also completed paper 3 review.
- Looked into integrating the fixes to code into the modules we have set up.
- Hours worked: 9
