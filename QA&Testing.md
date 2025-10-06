QA & Testing

This document outlines the QA process followed by the team, incorporating insights from conversations with the QA engineer (Safa). The goal is to clarify how the QA team handles test planning, execution, defect management, and the release process. It includes questions that remain relevant and need further clarification where necessary. 

 

1. Requirements Review and Test Planning 

Overview: 

After the sprint planning/sync meeting, QA prepares an Excel sheet with all task descriptions, links to Jira, and comments from the meeting. Tasks are classified into the following categories: 

BE/internal tasks: No QA required. 

Existing feature enhancements: Test cases are based solely on task descriptions. 

New features: QA prepares written test cases and links the document to Jira. 

Tasks requiring specific setup: For some tasks, a specific environment setup is required, often supported by the backend team. If this setup is too complex to simulate in staging, testing is deferred to production. 

 

Refer to “Verify-New Features” sheet in this document:  

[CoolAutomation-Sanity-Smoke.xlsx - Google Sheets](https://docs.google.com/spreadsheets/d/136Xm0xOr7nYjbtKEiZ8nIMhs16ZZZIpY/edit?gid=512593224#gid=512593224) 

Existing Feature Enhancements 

Test cases for these tasks are based solely on task descriptions. For some tasks, like tooltips updates, the QA team (Safa) updates an Excel document and highlights checked/passed areas, attaching it to Jira after testing. When task descriptions are short, they rely on these for expected behavior. 

Test Data & Environment Preparation: 

Test environment setups are generally minimal. For specific tasks requiring setup, QA coordinates with Adam or the backend team to simulate the environment. If the environment simulation is too complex, the task is deferred for testing in production. 

 

2. Test Case Preparation and Execution 

Timeline: 

Stage 1: Test case preparation based on task descriptions and requirements, while development progresses. 

Stage 2: Execution of test plans, defect reporting, and verification. 

Coverage and Traceability: 

The QA team uses the task description to ensure test case coverage. QA team copies the task description into the test case document and marks what is covered. Before moving tasks to "Ready for Product," the description is reviewed again to ensure all points are addressed. 

 

3. Defect Management 

Defect Prioritization: 

High Priority: Showstopper bugs that must be fixed immediately. 

Medium Priority: Important bugs that should be fixed soon but do not block the release. 

Low Priority: Non-critical issues that can be addressed later. 

In the current process, for new tasks, the QA team aims to address and fix all bugs before moving to the product stage, unlike the previous practice where low-priority issues could remain open. 

 

4. Jira Workflow and Task Phases 

Task Phases Relevant to QA: 

Ready for QA: Dev moves tasks here after completing development and deploying to stg. 

QA Reopen: Used when tasks fail smoke testing and require developer attention. 

In QA: When a task passes smoke testing and is undergoing full QA testing. 

Ready for Product: Once QA passes with no high/medium bugs, the task moves to this phase. 

Product Reopen: Product team reopens tasks if they fail product approval. 

Ready for Production: Product team moves tasks here once all criteria are met. 

 

Refer to “Control-Sanity” and “Professional-Web” sheets for smoke tests in this document: [CoolAutomation-Sanity-Smoke.xlsx - Google Sheets](https://docs.google.com/spreadsheets/d/136Xm0xOr7nYjbtKEiZ8nIMhs16ZZZIpY/edit?gid=512593224#gid=512593224) 

 

 

5. Release Process 

Overview: 

Sprint Status: QA team prepares the sprint status using Jira filters. Having bugs documented and prioritized is critical for this. 

Code Freeze: Occurs one day before the release. No code changes are expected except for critical/high bug fixes. During this time, QA performs a full sanity test for the application. 

Release Day: Typically scheduled on Sunday mornings. All dev and QA teams are present to deploy and verify the move from staging to production. 

Post-Release Sanity Check: After the deployment, QA performs a quick sanity test, focusing on high-priority test cases. 

Criteria for "Ready for Production": 

Initially, tasks were moved to "Ready for Production" when there were no high/medium defects. Now, the team tries to address all bugs before moving tasks to "Product Approval." If bugs remain, they are discussed with the product team. 

Tracking Low/Medium Defects: 

All defects, including low and medium priority ones, are documented for tracking. If a task is moved to Ready for Production with existing low/medium bugs, these are marked as known issues. This ensures easier tracking and follow-up in future sprints. 

Defects are linked to the main or sub-tasks in Jira to ensure traceability, especially if the task proceeds to production with outstanding non-blocker bugs. This helps both QA and development teams keep track of the known issues in the system and handle them efficiently in subsequent sprints. 

6. QA-Reopen Process 

Handling Failed Tasks: 

If a task does not pass smoke testing, it is sent back to QA Reopen, and no separate bug ticket is created. Instead, the reason is addressed in the comments. 

For issues found during more extensive testing, new bug tickets are opened. If there are multiple tickets related to the same feature, Safa opens a new bug for each issue. 

When developers notify those multiple bugs stem from the same code origin, QA team consolidates the issues by keeping one bug and deleting the duplicate. However, this isn't always clear from the beginning, as QA cannot always tell whether the bugs are related to the same origin.