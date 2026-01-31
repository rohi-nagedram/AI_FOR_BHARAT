# Project: SchemeSense AI


## 1. Problem Overview
Citizens often apply for government schemes without clearly understanding eligibility conditions.  
Scheme rules are scattered across PDFs and websites and written in complex legal language.  
As a result, many applications are rejected without clear reasons or corrective guidance.  
This creates frustration for citizens and increases unnecessary workload for government offices.


## 2. Target Users
- Citizens applying for central or state government schemes
- First-time applicants with low awareness of eligibility rules
- Users with limited digital literacy
- Government helpdesk or facilitation centers (secondary users)


## 3. Goals of the System
- Help users understand scheme eligibility before applying
- Clearly explain rejection reasons in simple language
- Reduce unnecessary and repeated applications
- Improve transparency and trust in government services


## 4. Functional Requirements


### FR-1: User Detail Collection
The system shall allow users to enter basic personal details such as age, income range, location, category, and occupation.


### FR-2: Scheme Rule Ingestion
The system shall ingest government scheme documents (PDFs or text) and extract eligibility rules.


### FR-3: Eligibility Evaluation
The system shall compare user details with extracted scheme rules to determine eligibility.


### FR-4: Rejection Reason Explanation
If a user is not eligible, the system shall clearly explain the specific reason for rejection.


### FR-5: Corrective Guidance
The system shall suggest actionable next steps when possible (for example, missing documents or unmet criteria).


### FR-6: Language Simplicity
The system shall present results in simple, easy-to-understand language.


## 5. Non-Functional Requirements


### NFR-1: Usability
The system should be easy to use for non-technical users and optimized for mobile devices.


### NFR-2: Performance
Eligibility results should be generated within a few seconds after user input.


### NFR-3: Scalability
The system should support a large number of concurrent users.


### NFR-4: Security and Privacy
User data must be securely stored and processed in compliance with data protection standards.


## 6. Assumptions
- Government scheme documents are publicly available.
- Users provide accurate information.


## 7. Constraints
- The system relies on the accuracy of official scheme documents.
- Internet access is required to use the system.


## 8. Out of Scope
- Actual submission of applications to government portals
- Manual verification by government officials
