# x) Read and summarize
Traficom: Cybermeter - User guide:

Summary and checklist of the assessment process:
- Initiate assessment: The management team decides to initiate an assessment, defines the scope of the assessment, and appoints a sponsor and a facilitator for the assessment
- Preparing for the assessment: The sponsor and facilitator determine the operational area to be assessed and the critical dependencies (systems, processes, data sets). They also identify the necessary subject matter experts from within the organization and agree on the assessment method and schedule.
- Conducting assessment: The facilitator conducts the assessment together with the other participants using the selected method and the Cybermeter self-assessment tool.
- Identifying development activities: The facilitator analyzes the results and together with the participants, defines the organization’s target level. Based on this, development measures are identified, prioritized, and documented in development plans
- Performing activities and update the assessment: The organization implements the development measures (e.g., as part of a broader development plan), updates the assessment, and if necessary, initiates a new assessment process.

Cybermeter maturity model:
- Maturity Levels (0–3): The model evaluates cybersecurity capabilities across four levels, ranging from weakest to strongest.
Level 0: Activities do not meet basic requirements.
Level 1: Activities meet basic requirements but are primarily ad hoc and vary depending on the situation.
Level 2: Activities are more advanced and comprehensive than at lower levels; there are documented processes and practices, sufficient resources and capabilities, and defined roles and responsibilities.
Level 3: Activities are advanced and comprehensive and are governed by organizational policies; performance objectives are established and monitored, and documented processes comply with standards and are continuously improved.
-  Key concepts: Key terms include “capability” (defined as the interplay of operating models/processes, personnel/competencies, and information/systems), the maturity model itself, “operating area” (critical services/functions and the processes, systems, and data resources critical to them), and the 11 assessed areas.
- Domains, objectives, and practices: Cybermeter comprises 11 domains (Critical, Risk, Dependencies, Asset, Access, Threat, Situation, Response, Workforce, Architecture, Program), a total of 52 objectives (3 to 5 per domain), and practices that measure the achievement of these objectives. Objectives and practices are divided into cybersecurity objectives (protection against cyber threats) and general management objectives (stabilization of operations; no management objectives have been set (yet) at Level 1).
- Maturity indicator level calculation model: The calculation is based on a scale from 0 to 3, divided into three levels:
Level 1: Practices are evaluated using four response options (“Not implemented,” “Partly implemented,” “Mostly implemented,” “Completely implemented”). If there are shortcomings in practical implementation, select option 1 or 2.
Stage 2: The maturity level of a target is determined by the proportion of implemented practices (options 3 and 4 are considered implemented). For Level 1, 100% of the practices at this level must be implemented; for Levels 2 and 3, more than 50% (>50%*) of the respective level as well as 100% of the underlying levels (a less stringent requirement than in C2M2).
Level 3: The maturity level of a domain corresponds to the lowest target maturity level within that domain (the principle of the weakest link).

The Cybermeter maturity report:
- Purpose and Target Audience: This is a more detailed report designed to analyze and present the assessment results, as well as to guide internal development. It is intended primarily for cybersecurity and risk management professionals, as well as other technical leaders.
- Presentation of Results: The results are presented across the 11 cybersecurity capabilities at levels 0 through 3—both in a domain-specific diagram and at the level of individual objectives.
- Calculation Logic in the Report: The calculation of maturity indicators follows the Cybermeter model described in Section 3.3. Compared to C2M2, Cybermeter uses a simpler assessment process for Levels 2 and 3, in which a level is considered achieved if, with respect to the respective objective, at least 50% of the practices at that level have been implemented.

Traficom: Kybermittari spreadsheet (The actual tool)

- Purpose & Basis: This is Traficom’s practical self-assessment tool (Excel workbook) for evaluating and further developing an organization’s cybersecurity maturity levels. It is based on the maturity model (Levels 0–3) and is aligned with C2M2 (including the CRITICAL category for critical services).
- Start & Language Selection (Summary, Muutokset, Changelog): On the Summary tab, you can specify the language (e.g., Suomi), the subject of the assessment/area of operation, and basic data. Muutokset is used for the organization's own change notes, while Changelog documents the version history.
- Assessment tabs (the 11 domains): There is a separate tab for each area—CRITICAL, ASSET, THREAT, RISK, ACCESS, SITUATION, RESPONSE, THIRD-PARTIES, WORKFORCE, ARCHITECTURE, and PROGRAM. There, individual practices/objectives are evaluated (typically on a scale from 0 = missing/not answered to 4 = fully implemented) and maturity scores (0–3) are calculated.
- Investments: Captures optional information on major cybersecurity expenditures/investments (over the past 24 months as well as planned expenditures for the next 12 months); this information is not included in the maturity assessment.
- Reports (R1–R7): Various analysis and chart tabs visualize the results from different perspectives—e.g., management view/NIST CSF mapping (R1, R3), maturity levels by domain and objective (R2), unimplemented Level 1 measures/areas for improvement (R4), general management practices (R5), percentage of compliance (R6), and detailed distributions (R7).

# a) Make-belief analysis

For this task I had some trouble with my excel, since the tab on my laptop is kind of not working. I tried in the past multiple steps to get it back to working. I constantly have open excel sheets on my desktop open, which can not be closed or edited. With this measure, it was already a blast to open the new excel file.

Setting & Participants
The assessment workshop takes place at NordicGrid Logistics, a mid-sized supply-chain company. Following the Kybermittari assessment process, the session brings together four people with different backgrounds:
Aino (Assessment Facilitator / Information Security Specialist): Guides the workshop and explains how Kybermittari scores maturity levels.
Mikko (Head of Logistics Operations – non-cybersecurity): Knows how warehouse and transport disruptions actually unfold on the floor.
Sara (Legal & Compliance Counsel – non-cybersecurity): Focuses on regulatory reporting obligations (such as NIS2 and GDPR) and contracts.
Jonas (IT Service Desk Lead): Handles daily user tickets, phishing reports, and system alerts.

The Discussion

Aino (InfoSec Facilitator): "Let’s move to the RESPONSE domain (Event and Incident Response, Continuity of Operations), specifically Objective 2: Analyze Cybersecurity Events and Declare Incidents. We already agreed that our Level 1 practices (2a and 2b) are implemented, and for Level 2 we have formal criteria written down (2c), a Jira tracking repository (2f), and a stakeholder contact list (2g). Now let’s look at RESPONSE-2d: 'Cybersecurity events are declared to be incidents based on established criteria.' How consistently do we actually apply those criteria?"

Jonas (IT Service Desk Lead): "Honestly, only when something is obviously broken. If a server goes offline, everyone follows the table and declares an incident right away. But last month, three warehouse tablets had suspicious login attempts from abroad, and two dispatchers clicked a convincing supplier phishing link. One shift lead logged it as a low-priority IT ticket, while another escalated it as a security incident."

Mikko (Head of Logistics Operations): "From the operations side, that makes sense—if the loading bay scanners keep working, my team doesn't think of it as an 'incident.' Nobody wants to trigger a major alarm over a suspicious email unless shipments stop."

Sara (Legal & Compliance Counsel): "That’s risky from a legal perspective, though. Under our customer contracts and incident notification timelines, unauthorized access to dispatcher accounts can trigger reporting duties even if the trucks are still rolling. If the criteria are applied inconsistently depending on who is on shift, we cannot call 2d 'mostly implemented.'"

Aino (InfoSec Facilitator): "I agree. Under Kybermittari’s rules, flawed or inconsistent practical execution means we should rate 2d as 2 – Partly implemented, and mark it as a development target for Q3. Now let’s check RESPONSE-2e: 'Cybersecurity incident declaration criteria are updated periodically and according to defined triggers, such as organizational changes, lessons learned from plan execution, or newly identified threats.'"

Mikko (Head of Logistics Operations): "Wait—did anyone update those criteria when we rolled out the new cloud warehouse ERP system six months ago, or when we onboarded our new cold-chain subcontractor?"

Jonas (IT Service Desk Lead): "No. The document still lists our old on-premise server names and doesn't mention third-party cloud API outages at all. We haven't touched it in over a year and a half."

Sara (Legal & Compliance Counsel): "And we certainly didn't update it after last autumn's tabletop exercise, even though we noticed back then that our thresholds for supplier incidents were unclear."

Aino (InfoSec Facilitator): "That makes RESPONSE-2e very clear: 1 – Not implemented. We will add updating the declaration criteria after system or supplier changes as a priority action for Q2. Interestingly, look at what Kybermittari’s calculation model does here: because we still have 3 out of 5 Level 2 practices implemented (60%, which is above the >50% threshold) and 100% of Level 1, Objective RESPONSE-2 still reaches Maturity Indicator Level 2—but flagging 2d and 2e highlights the exact operational blind spots we need to fix next."

<img width="1354" height="666" alt="image" src="https://github.com/user-attachments/assets/25427f41-d337-482e-955a-ce10ab7857b9" />


# b) Sucks or succeeds
"sucks":
- Only inviting one narrow perspective (e.g., IT alone, as also mentioned in the exercise before): Because Kybermittari covers 11 domains and 52 objectives—including governance, risk, third parties, workforce, and incident response—relying solely on a single technical person produces blind spots in operations, legal, or management. So it is more helpful to cover up multiple positions in one Department.
- Stalling after scoring (ignoring Steps 5.4–5.5): Generating charts (R1–R7) without prioritizing concrete development actions, assigning owners, or updating the assessment after organizational or system changes turns a diagnostic tool into a one-off spreadsheet.
- Optimistic self-deception and "averaging away" weaknesses: Rating practices as 3 – Mostly implemented or 4 – Completely implemented when real execution is flawed (against the guide's instructions), or looking only at high percentage averages in report R6 while ignoring low objective scores in R2 and R4, creates a false sense of security.
- Skipping clear scope & critical dependencies (Step 5.2): Assessing "the whole company" vaguely without defining the operating area and critical services, systems, processes, and data assets leads to generic guesswork rather than actionable insights.

"succeeds":
- Bringing cross-functional voices to the table (Step 5.3): Combining cybersecurity/IT specialists with operational leads, risk/legal staff, and decision-makers surfaces realistic friction points, such as workarounds, unclear escalation triggers, or unmaintained documentation, that no single role sees on its own.
- Anchoring it in real business & operational risk (Steps 5.1–5.2): Scoping the assessment around truly critical services and their key dependencies (processes, systems, data) makes the results directly relevant to continuity and risk management instead of abstract theory.
- Turning reports (R2, R4, R5, R7) into a prioritized roadmap (Step 5.4): Using R4 to spot unfulfilled Level 1 practices, R5 to check cross-domain management balance (resources, documentation, policies, monitoring), and R2/R7 to compare current state against realistic target levels turns raw scores into a clear action plan.
- Treating it as an iterative cycle tied to change (Step 5.5): Re-evaluating after major system rollouts, supplier changes, incidents, or exercises—and carrying over previous results via Export / Import for comparison—makes progress measurable over time.


# c) Competition
There are two particularly obvious models for comparison, since both are even directly referenced in the guide and in the Excel spreadsheet (C2M2 and NIST CSF)

1. C2M2 (Cybersecurity Capability Maturity Model – U.S. Department of Energy)
Kybermittari is directly derived from C2M2 (specifically C2M2 v2.1), making C2M2 its closest direct alternative for maturity-based capability assessment.

- Benefits compared to Kybermittari:
Stricter maturity scoring: To reach Maturity Indicator Level 2 or 3 in C2M2, an organization must implement 100% of the practices at that level (and lower levels), whereas Kybermittari uses a lighter >50% threshold at levels 2 and 3. This makes C2M2 harder to "pass" with partial gaps.
International recognition: Widely recognized globally across energy and critical infrastructure sectors without needing translation or local adaptation.

- Downsides compared to Kybermittari:
Less encouraging for incremental progress: Because a single missing practice blocks reaching the next level in C2M2, organizations doing substantial improvement work may still appear stuck at a lower score.
Missing Finnish/national context: Unlike Kybermittari, C2M2 does not include the dedicated CRITICAL domain tailored to national security-of-supply critical services or localized Finnish/Swedish terminology.

2. NIST Cybersecurity Framework (NIST CSF)
The NIST CSF (which Kybermittari maps to via its NISTmap and R1/R3 tabs) is one of the most widely used frameworks for structuring, assessing, and communicating cybersecurity posture.

- Benefits compared to Kybermittari:
Global industry standard: Broadly understood by international partners, auditors, boards, and vendors across virtually all industries.
Flexible outcome-based structure: Organized around core functions (Identify, Protect, Detect, Respond, Recover) that integrate easily with existing risk management and governance frameworks.

- Downsides compared to Kybermittari:
Not a ready-to-use self-assessment spreadsheet out of the box: NIST CSF defines high-level outcomes rather than a built-in, step-by-step scoring tool with pre-calculated maturity indicator levels (0–3) and ready-made visual reports like Kybermittari's Excel workbook
Higher setup effort for SMEs: Organizations often have to build or buy their own assessment templates or consulting tools to operationalize NIST CSF, whereas Kybermittari provides a free, self-contained Excel tool with built-in calculation rules and reporting.


# sources
Tero Karvinen (n.d.). Kybermittari - Traficom security maturity spreadsheet. https://terokarvinen.com/kybermittari/

Traficom (n.d.). Cybermeter National framework for the assessment of cybersecurity capabilities User guide. https://terokarvinen.com/kybermittari/files/Kybermittari_Cybermeter_User_Guide_V1.pdf

U.S. Department of Energy (DOE) – C2M2 Portal (n.d). https://c2m2.doe.gov/

U.S. Department of Energy (CESER) – Cybersecurity Capability Maturity Model (C2M2): https://www.energy.gov/ceser/cybersecurity-capability-maturity-model-c2m2

National Institute of Standards and Technology (NIST) – Cybersecurity Framework: https://www.nist.gov/cyberframework

NIST – The NIST Cybersecurity Framework (CSF) 2.0 (NIST CSWP 29): https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20

Traficom / National Cyber Security Centre Finland – Kybermittari - Cybermeter: https://www.kyberturvallisuuskeskus.fi/en/our-services/situation-awareness-and-network-management/kybermittari-cybermeter
