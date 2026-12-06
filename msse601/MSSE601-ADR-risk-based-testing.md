MSSE601-ADR-risk-based-testing
Name: Carolann Mora 
Course: MSSE 601 – Software Engineering Fundamentals 
Term: Fall 2026 

Context 

During Week 7, I drove and wrote the testing strategy for the Golden Bike Shop Software Quality & Test Plan. The team had limited time to verify an implementation that still lacked some functionality, including authentication and availability-by-period searches. Automated test coverage was also limited. The decision was how to allocate testing effort without overstating what the system could do or what had been verified.

Options

Option 1: Test every requirement to the same depth. This would provide more uniform coverage but consume time on requirements with different levels of risk and potentially leave critical scenarios insufficiently tested.

Option 2: Test only basic successful workflows. This would be quicker, but would provide little evidence about concurrency conflicts, boundary conditions, or failure scenarios.

Option 3: Prioritize testing by risk. This would concentrate effort on requirements where failures could have the greatest operational impact, while explicitly recording what remained partially tested, unsupported, or untested.

Decision

I chose Option 3: risk-based testing, grouping the non-functional requirements (NFRs) into three tiers, as in Table 4 of the test plan:

•	Tier 1 - Deep testing: NFR-01 (data consistency), NFR-02 (concurrent transaction integrity), and NFR-03 (telemetry freshness).
•	Tier 2 - Targeted testing: NFR-04 (security), NFR-05 (pricing), and NFR-08 (usability).
•	Tier 3 - Limited testing: NFR-06 (recovery) and NFR-07 (operational reliability).

These tiers define the intended testing priorities; they do not mean that all planned tests were implemented or passed.

Reasoning
I prioritized NFR-01, NFR-02, and NFR-03 because inconsistent records, duplicate reservations, and stale telemetry could lead to incorrect operational decisions. Given the team’s limited testing capacity, deeper checks of these risks offered more value than spreading effort equally across every requirement. Basic workflow testing alone would not expose important concurrency and boundary failures.

The team disagreed on breadth. One view was to give roughly equal attention to every requirement, so nothing was overlooked. I argued for risk-based testing because time was limited and failures involving data consistency, concurrent transactions, or stale availability could have a much greater impact than a minor usability issue. Our first ranking put six of eight requirements at high priority, which meant we had barely made a trade-off, so we ranked the requirements into tiers.

The incomplete implementation also limited what could be verified. For example, missing authentication meant the security gap could not be treated as a passing result, while unsupported availability-by-period functionality could not be fully tested. Recording these limitations was necessary to keep the test plan credible.

Consequences

The decision focused effort on data integrity and reservation-related risks, but accepted less testing evidence for security, encryption, performance, recovery, and usability. It also made the testing plan dependent on clear reporting: stakeholders must distinguish intended coverage from tests run, and a high-priority test that remains incomplete still represents unresolved risk.
With more time and a more complete implementation, I would first expand Tier 1 with boundary, repeated-execution, and concurrency tests, then increase security and recovery coverage. I would revisit the tier assignments if new defects, implementation changes, or production-readiness requirements showed that a lower-tier risk had become more significant.

Evidence
•	Week owned: Week 7 - Week 7 Software Quality & Test Plan
•	Where the decision shows up: Section 5, “Where We Stop, and the Risk We Accept,” and Section 7.1,” Risk-Based Testing Boundary”, in Section 8, “Team Decision Record.”
•	AI use: AI assisted with reviewing and editing the ADR for clarity and consistency. I revised the suggestions to reflect my decision and reasoning. 
<img width="468" height="637" alt="image" src="https://github.com/user-attachments/assets/7e0936ba-3a92-422d-8638-3388d952ff1f" />

## MSSE 610 – December 6, 2026

Name: Carolann Mora  
Course: MSSE 610 – Software Requirements and Processes  
Term: Fall 2026

### Context

In Week 4 I owned the story map and its version 2.0 priority line. Our driver, D1, covers staff search and availability, not workshop booking, but the owner wanted March tune-ups bookable in January (A23) after double-booked bays the previous spring (A16). FR-07 checked bay overlaps only, and our scheduling tests had not passed. On November 13 the owner settled capacity: bays, mechanics and hours (A17), a quarter of each day held back (A18), a one-month window (A23), and booking by staff and customers (A22).

### Options

1. All later: keep workshop booking out of version 2.0, as our November 11 forum answer proposed.
2. All in: include customer online booking (S-12), since A22 allows it.
3. Staff booking in, online later: ship staff booking, the held-back share and broken-slot handling (S-11, S-13, S-14) and put S-12 below the line.

### Decision

I argued for Option 3, and the team adopted it in Week 4, Section 4.

### Reasoning

All later would miss the owner's one dated request (A23), and his November 13 answers removed the reason to wait. Staff booking covers the 30 to 40 weekly bookings he expects in January and February, so A23 did not need online booking. S-12 adds a new user role and reopens our Week 3 login gap. S-13 and S-14 directly answer the double-booking he reported (A16).

### Consequences

Version 2.0 carries three workshop requirements (FR-21 to FR-23) outside D1, and they drew the most findings: Q06 mixed rolling and calendar months (Week 5), and FR-22 could not be calculated without daily bay hours (W6-P06). It also limited what we could promise: in Week 6 I argued for answering "partly" on on-time tune-ups, because we prevent overbooking but cannot warn staff when a job runs over (A17).

The Week 7 budget cut made All later stronger. We kept the decision because "to catch the season" is the same reason behind A23 (Week 7 Change Impact Analysis, Section 4). I will revisit it if the owner changes the held-back share (A18), confirms different bay hours, or online demand outgrows counter booking.

### Evidence

- Week owned: Week 4, Stories, Comparison and Process Choice (package v1.3). The decision appears in Section 4, "Story Map and Priority," and in that week's Records, Decision Record.
- First recorded: Week 4 reflection (November 15, 2026), Section 2, "What I Contributed, and the Decisions I Drove." The Week 6 reflection records the "partly" answer.
- Later evidence: Week 6 Records, W6-M04, W6-P06 and W6-C07; Week 7 Change Impact Analysis, Section 4.
- AI use: AI did not contribute to the decision. Week 4's AI Use Record covers a separate task, translating UC-03 into user stories. AI assisted with reviewing and editing the ADR for clarity and consistency. I revised the suggestions to reflect my decision and reasoning.



