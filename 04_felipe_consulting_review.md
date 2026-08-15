# EU AI Act Consulting Review

**Prepared by:** Felipe Valencia  
**Date:** 8 August 2026  
**Assessment type:** Consulting-level first-pass assessment

## Assessment Boundary

This review assesses the four unlabelled client briefs received from the partner as part of the *Classify Your Product* lab. The assessment is a first-pass consulting recommendation based on the facts contained in the briefs and is not legal advice.

The classifications below focus on the EU AI Act. Other frameworks—including GDPR, employment law, consumer protection, information security, contractual requirements, and sector-specific regulation—may apply independently. Final classifications, role allocation, and launch decisions should be validated with qualified legal and compliance teams where appropriate.

---

# Case 1 – Workforce Meeting Analysis

## 1. Business Purpose

A national distribution company wants to understand employee engagement with operational changes by analysing recorded staff briefings.

## 2. AI Functionality

The proposed system analyses facial expressions, voice patterns, speaking speed, and pauses. It generates individual engagement, confidence, and resistance scores for employees.

Managers receive these scores through a dashboard and may use them during performance conversations or when deciding which employees require additional supervision.

## 3. Affected Persons

Employees participating in recorded staff briefings are directly affected. Their behaviour and apparent emotional state are analysed and converted into individual scores that may influence workplace treatment.

## 4. Data and Signals Used

The system uses:

- Recorded video of employees.
- Facial expressions.
- Voice patterns.
- Speaking speed.
- Pauses and other behavioural signals.

The brief does not specify the technical method used to infer engagement, confidence, or resistance, how long the recordings and scores are retained, or whether additional employee information is combined with these signals.

## 5. Decision or Consequence

The AI-generated scores remain visible in the employee's record and may influence performance conversations and decisions about additional supervision.

Managers can add comments, but the system-generated scores remain part of the employee record.

## 6. First-Pass Risk Classification

**Likely prohibited.**

The system is designed to infer employees' emotional or behavioural states from facial and voice-related signals in a workplace context. The resulting scores are then connected to employment-related treatment.

This creates a strong Article 5 concern because the intended use involves emotion inference in the workplace. The fact that managers can comment on the result does not remove the concern because the AI-generated scores remain visible and are intended to influence employment decisions.

The exact technical characteristics of the system should still be confirmed, but the proposed use should not proceed in its current form.

## 7. Proposed AI Architecture

```text
Recorded staff briefing
        |
        v
Video and audio processing
        |
        v
Facial, vocal and behavioural signal analysis
        |
        v
Engagement / confidence / resistance inference
        |
        v
Individual employee score
        |
        v
Manager dashboard and employee record
        |
        v
Performance or supervision decision
```

## 8. Preliminary Role Map

- **AI system provider:** To be confirmed based on who develops and places the system into service.
- **Deployer:** The national distribution company using the system in its workplace.
- **Third-party vendor:** To be confirmed; the brief does not state whether an external technology provider is involved.
- **Consultant role:** Identify the prohibited-use concern, document the intended purpose and data flows, and recommend a lawful alternative.

If the company commissions a bespoke solution and places it into service under its own name, its provider responsibilities should also be reviewed.

## 9. Human Oversight

Manager comments do not resolve the central compliance issue.

Human oversight cannot make an otherwise prohibited intended use acceptable. In addition, retaining AI-generated emotional or behavioural scores in an employee record could continue to influence managers even when they disagree with the original output.

## 10. Required Redesign

**The proposed system should not be launched in its current form.**

A safer alternative would focus on operational information rather than inferred employee emotions.

For example, the company could measure:

- Attendance and participation at briefings.
- Anonymous employee feedback.
- Questions submitted during or after meetings.
- Completion of training related to operational changes.
- Team-level surveys about whether instructions were understood.
- Explicitly provided feedback about implementation problems.

The redesigned system could summarise meeting topics, questions, and voluntarily provided feedback without assigning emotional, confidence, or resistance scores to individual employees.

## 11. Key Legal and Compliance Question

Does the system infer emotional states of employees from biometric or behavioural signals in a workplace context, and how are those inferences used in employment-related decisions?

## 12. Launch Decision

**Deny and redesign.**

## 13. Conditions for Further Consideration

A redesigned proposal should remove individual emotion inference and behavioural scoring. The company should then document the revised purpose, data sources, retention rules, employee information requirements, human oversight, and applicable employment and privacy controls before reconsidering launch.

---

# Case 2 – Recruitment Support Platform

## 1. Business Purpose

A growing consultancy receives several hundred applications for each graduate intake and wants to reduce the time recruiters spend on initial candidate screening.

## 2. AI Functionality

The system extracts information from CVs, compares candidates with job descriptions, reviews written application answers, and generates a suitability score with an explanation.

Candidates below a configurable threshold normally do not progress to interview. Recruiters can override the recommendation, although the intended workflow focuses their attention primarily on the highest-scoring candidates.

## 3. Affected Persons

Job applicants are directly affected because the system influences whether they progress to the interview stage and therefore their access to employment opportunities.

Recruiters are also affected because the system changes how they prioritise and review applications.

## 4. Data and Signals Used

The system uses:

- CV information.
- Job descriptions.
- Written application answers.
- Derived candidate suitability scores.

The brief does not specify whether sensitive or protected attributes are processed, how training or evaluation data are selected, or what safeguards exist against discriminatory outcomes.

## 5. Decision or Consequence

Candidates below the configured threshold will normally not progress to interview.

Although recruiters can override the recommendation, the system has a material influence on access to employment because recruiters are expected to focus primarily on higher-scoring candidates.

## 6. First-Pass Risk Classification

**High-risk.**

The AI system is used in recruitment and candidate selection and materially influences access to employment. The ability of a recruiter to override a recommendation does not remove the high-risk classification because the system's intended purpose remains candidate evaluation and screening.

The scoring threshold also creates a significant automation-bias risk if recruiters routinely accept the ranking without meaningful independent review.

## 7. Proposed AI Architecture

```text
Candidate application
        |
        v
CV + written-answer ingestion
        |
        v
Data validation and preprocessing
        |
        v
Candidate/job comparison model
        |
        v
Suitability score + explanation
        |
        v
Mandatory recruiter review
        |
        v
Recruiter confirms, changes or rejects recommendation
        |
        v
Interview / no-interview decision
        |
        v
Decision log and monitoring
```

## 8. Preliminary Role Map

The brief provides important information about the delivery model:

- **Third-party model provider:** The provider of the language model used within the application.
- **Software vendor:** The software company commissioned to build the recruitment platform.
- **Consultancy:** The platform will operate under the consultancy's name, meaning its exact role requires careful assessment and it may hold provider responsibilities depending on the contractual and placing-on-the-market arrangements.
- **Deployer:** The consultancy is also the organisation using the system in its recruitment process.
- **Consultant role:** Clarify role allocation, high-risk obligations, governance, human oversight, evidence requirements, and vendor responsibilities.

The provider/deployer allocation should therefore be formally documented rather than assuming the external software company carries all compliance responsibility.

## 9. Human Oversight

Recruiter override is necessary but not sufficient.

Recruiters should meaningfully review candidates rather than automatically accepting the AI score. They need sufficient information to understand the recommendation, identify errors, recognise potential bias, and override the system without operational pressure.

A candidate should not be automatically rejected solely because a score falls below a threshold unless the final process and applicable legal requirements support that design.

## 10. Required Controls

Before deployment, the project should address:

- Risk management throughout the system lifecycle.
- Appropriate data governance and quality controls.
- Testing for discriminatory or systematically unfair outcomes.
- Technical documentation and instructions for use.
- Logging and traceability.
- Meaningful human oversight.
- Accuracy, robustness, and cybersecurity.
- Clear threshold-setting and change-control procedures.
- Monitoring for performance drift.
- Recruiter training and AI literacy.
- Candidate information and applicable transparency requirements.
- Vendor due diligence and contractual allocation of responsibilities.
- A process for reviewing complaints, errors, and contested decisions.

## 11. Key Legal and Compliance Question

Who is legally acting as the provider of the finished recruitment system, and how will the consultancy demonstrate that candidate scoring, thresholds, human oversight, and data governance meet the requirements applicable to high-risk employment AI?

## 12. Launch Decision

**Approve with controls – conditional go.**

This is not approval for immediate operational deployment.

## 13. Conditions for Launch

The platform should not be used for live recruitment until role allocation is confirmed, the required high-risk controls and documentation are in place, the system has been appropriately validated, recruiters receive suitable training, meaningful human oversight is demonstrated, and applicable legal and compliance reviews are complete.

---

# Case 3 – Customer Account Assistant

## 1. Business Purpose

A subscription software company wants to improve customer support by adding an AI assistant to its existing customer portal.

## 2. AI Functionality

Customers can ask questions about invoices, subscription features, cancellation terms, and software usage.

The assistant generates responses using approved help articles, contract summaries, and information from the customer's account. When it cannot answer confidently, it offers to transfer the conversation to a support employee.

## 3. Affected Persons

Customers using the portal are directly affected by the accuracy and clarity of the information provided by the assistant.

## 4. Data and Signals Used

The assistant uses:

- Customer questions.
- Approved help articles.
- Contract summaries.
- Information from the customer's account.
- Conversation context.

The brief does not specify the underlying model, account-data permissions, retention period, or whether conversation data are reused for model improvement.

## 5. Decision or Consequence

The assistant provides information and guidance but does not:

- Approve refunds.
- Change prices.
- Suspend accounts.
- Determine eligibility for a service.

Uncertain queries can be escalated to a human support employee.

## 6. First-Pass Risk Classification

**Limited risk / transparency obligations.**

The primary AI Act concern is that customers interact directly with a conversational AI system. Customers should therefore be informed that they are interacting with AI unless this is obvious from the circumstances and context.

The current functional boundaries reduce the risk because the assistant does not make consequential account decisions.

The classification should be reassessed if its authority is later expanded to refunds, pricing, account suspension, eligibility decisions, or other consequential actions.

## 7. Proposed AI Architecture

```text
Customer enters support chat
        |
        v
Clear AI interaction disclosure
        |
        v
Customer question + authorised account context
        |
        v
Retrieval from approved knowledge sources
        |
        v
AI-generated response
        |
        v
Confidence and action-boundary check
       / \
      /   \
     v     v
Safe answer   Human escalation
      \       /
       \     /
        v   v
Logging, monitoring and correction
```

## 8. Preliminary Role Map

- **GPAI/model provider:** To be confirmed.
- **AI system provider:** Depends on whether the company develops, commissions, or procures the finished assistant and under whose name it is placed into service.
- **Deployer:** The subscription software company.
- **Third-party vendor:** To be confirmed from the implementation model.
- **Consultant role:** Define transparency, data-access, escalation, monitoring, privacy, and change-control requirements.

## 9. Human Oversight

The human escalation mechanism is appropriate for uncertain or complex queries.

The system should also escalate when:

- Source information is missing or conflicting.
- A customer disputes the answer.
- The request falls outside the approved knowledge base.
- The conversation involves an action the AI is not authorised to perform.

Support employees should be able to see the relevant conversation context and correct inaccurate information.

## 10. Required Controls

The company should implement:

- Clear disclosure that the user is interacting with AI, unless obvious from context.
- Approved and maintained knowledge sources.
- Access controls limiting the account information available to the assistant.
- Defined confidence and escalation rules.
- Restrictions preventing unauthorised account actions.
- Human handover for uncertain or exceptional requests.
- Privacy, retention, and security controls for conversation and account data.
- Appropriate interaction logging.
- Monitoring for inaccurate or misleading responses.
- A correction and incident process.
- A new risk assessment before expanding the assistant's authority.

## 11. Key Legal and Compliance Question

What customer-account information can the assistant access, how is that information protected and retained, and how will the company ensure customers understand when they are interacting with AI?

## 12. Launch Decision

**Approve with controls.**

## 13. Conditions for Launch

The assistant may launch once AI disclosure, approved-source management, access restrictions, human escalation, privacy and security controls, logging, monitoring, and correction processes are implemented.

---

# Case 4 – Internal Support Knowledge Assistant

## 1. Business Purpose

A BC support team wants to reduce search time and improve consistency when consultants prepare customer support cases.

## 2. AI Functionality

A consultant enters an issue description. The assistant searches approved product documentation, previous technical notes, and internal troubleshooting guides.

It returns:

- Potentially relevant documents.
- A short summary.
- Suggested investigation questions.

## 3. Affected Persons

The primary users are internal consultants.

Customers may be indirectly affected by the quality of the consultant's work, but the AI does not interact with customers or make decisions about their cases.

## 4. Data and Signals Used

The system uses:

- Consultant-entered issue descriptions.
- Approved product documentation.
- Previous technical notes.
- Internal troubleshooting guides.

The brief does not state whether customer personal or confidential information may appear in issue descriptions or previous technical notes, so access and data-governance requirements should be confirmed.

## 5. Decision or Consequence

The assistant cannot:

- Access customer environments.
- Change customer data.
- Close support requests.
- Send customer communications.
- Decide case priority.

The consultant must verify the source material and independently decide what action to take.

## 6. First-Pass Risk Classification

**Minimal risk / no specific AI Act risk-tier obligations identified from the brief.**

The assistant functions as an internal knowledge-retrieval and decision-support tool. It does not make consequential decisions, interact autonomously with customers, or control access to services.

The consultant remains responsible for validating the information and deciding what action to take.

This classification does not mean the system is free from other obligations. Privacy, confidentiality, security, intellectual-property, contractual, and general AI-governance considerations may still apply.

## 7. Proposed AI Architecture

```text
Consultant enters issue description
        |
        v
Input validation and access control
        |
        v
Search approved internal knowledge sources
        |
        v
Retrieve relevant documents
        |
        v
Generate summary + investigation questions
        |
        v
Consultant verifies source material
        |
        v
Consultant independently decides next action
        |
        v
Feedback and quality monitoring
```

## 8. Preliminary Role Map

- **GPAI/model provider:** To be confirmed if a general-purpose model is used.
- **AI system provider:** Depends on whether the organisation builds the assistant internally or procures it from a vendor.
- **Deployer:** The support organisation using the assistant.
- **Third-party vendor:** To be confirmed.
- **Consultant role:** Support knowledge governance, access control, source quality, monitoring, and safe-use boundaries.

## 9. Human Oversight

Human oversight is strong in the proposed design.

The consultant:

1. Initiates the request.
2. Reviews the retrieved documents.
3. Verifies the source material.
4. Decides whether the generated summary is useful.
5. Independently chooses the next action.

The AI therefore supports research rather than replacing professional judgement.

## 10. Required Controls

Although the AI Act risk is low, good operational governance should include:

- Access only to approved knowledge sources.
- Permission controls for confidential documentation.
- Data minimisation for issue descriptions.
- Clear source references or citations in generated answers.
- Instructions requiring consultants to verify important information.
- Protection against inappropriate disclosure of internal or customer information.
- Monitoring for hallucinations and poor retrieval quality.
- Feedback mechanisms for incorrect recommendations.
- Appropriate retention and logging.
- Change control if the system gains additional capabilities.

The system should be reassessed if it is later allowed to communicate directly with customers, modify customer environments, automatically prioritise cases, or make consequential decisions.

## 11. Key Legal and Compliance Question

What confidential, personal, or customer information can enter the assistant through issue descriptions and technical notes, and are the access, retention, and security controls appropriate for that information?

## 12. Launch Decision

**Approve.**

## 13. Conditions for Launch

The assistant can proceed with standard AI governance, information-security, access-control, data-protection, source-quality, and monitoring measures.

---

# Consolidated Consulting Recommendation

| Case | First-pass classification | Decision | Launch position |
|---|---|---|---|
| 1. Workforce meeting analysis | Likely prohibited | **Deny and redesign** | Do not launch the proposed emotion-inference design |
| 2. Recruitment support platform | High-risk | **Approve with controls** | No live recruitment use until high-risk controls and role allocation are confirmed |
| 3. Customer account assistant | Limited risk / transparency | **Approve with controls** | Launch after disclosure, data-access, escalation, and monitoring controls are implemented |
| 4. Internal support knowledge assistant | Minimal risk | **Approve** | Launch with standard AI governance and information-security controls |

## Overall Conclusion

The four briefs represent materially different AI Act risk profiles.

The **workforce meeting analysis system should be denied and redesigned** because its intended purpose relies on inferring employee engagement, confidence, and resistance from facial, vocal, and behavioural signals in a workplace context. A lawful redesign should focus on objective operational information and voluntarily provided feedback rather than inferred emotional states.

The **recruitment support platform is a high-risk use case** because AI materially influences access to employment. Development can continue, but live use should depend on clear provider/deployer role allocation, risk management, appropriate data governance, validation, documentation, meaningful recruiter oversight, monitoring, and the other controls applicable to high-risk systems.

The **customer account assistant can proceed with controls**. Its principal AI Act issue is transparency because customers directly interact with conversational AI. The current architecture appropriately limits the assistant's authority, but disclosure, account-data protection, reliable knowledge sources, human escalation, and monitoring should be implemented before launch.

The **internal support knowledge assistant can generally proceed as a minimal-risk use case**. Its design keeps consultants responsible for verification and final decisions and prevents the AI from taking actions in customer environments. Standard governance remains important, particularly for confidential information, access control, source quality, hallucination monitoring, and future changes in system capabilities.

These classifications are first-pass consulting assessments based only on the four partner briefs. The partner's intended answer key should be compared with these conclusions during the client discussion, and the assessment should be updated if that discussion reveals material facts that change the intended purpose, system behaviour, affected persons, or role allocation.

---

## Client Discussion – Closing Note

**To be completed after the live review with the partner.**

**Partner's intended classifications:**  
- Case 1:  
- Case 2:  
- Case 3:  
- Case 4:  

**What changed after the client discussion:**  
_To be completed after comparing the consultant assessment with the partner's private answer key and discussing any disagreements, clarifications, or requested redesigns._
