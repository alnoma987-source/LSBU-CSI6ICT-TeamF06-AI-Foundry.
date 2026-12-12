# SharePoint lists used by the Power Apps build (CW02F06-43)

These are the three lists the canvas app reads and writes. They replace the in-app
collections (`colRequests`, `colHistory`) used up to Sprint 3, so requests survive
closing the app. Columns were checked against the live lists on 12 Dec 2026.

## Opportunity_Intake (one row per request)

| Column | Type | Notes |
|---|---|---|
| Title | Text | Request title |
| RequestID | Text | `AIF-2026-xxx`, set by the app |
| Department, BusinessOwner, Route, CurrentTools, Frequency | Text | Intake form |
| ProcessDescription, PainPoints | Multiple lines | Intake form |
| PeopleInvolved, HoursEachTime | Number | Intake form |
| WeeklyHoursSpent | Number | Frequency x people x hours each time |
| ExpectedBenefit | Text | Efficiency, Financial, Service, Risk Reduction, Data, Strategic |
| PersonalDataGDPR, FinancialData | Yes/No | Data switches |
| DPIACheckStatus | Text | Not required, Hold, Approved |
| LifecycleStatus | Text | New Requests, Triaged/Backlog, In Delivery, Completed, Deferred, Rejected, Needs information |
| RequesterEmail | Text | Used so requesters only see their own requests |
| SubmittedOn | Date and time | |
| Scored | Yes/No | |
| SA, BP, SV, CX, RR | Number | Triage scores 1 to 5 |
| Priority | Number | 0 to 100 |
| Tier | Text | High, Medium, Low |
| EstWeeklyHoursSaved | Number | Foundry estimate at triage |
| DecisionReason | Multiple lines | Shown to the requester |
| RequesterReply | Multiple lines | Requester's answer to "Needs information" (CW02F06-44) |
| Verified, VerifiedWeeklyHours, VerifiedBenefit, VerifiedBy | Yes/No, Number, Text, Text | Benefits after delivery (CW02F06-31) |
| IsSample | Yes/No | Synthetic sample rows |

## Request_History (audit log)

| Column | Type |
|---|---|
| RequestID | Text (`SETTINGS` for settings changes) |
| At | Date and time |
| By | Text (user's full name) |
| What | Multiple lines |

## Triage_Settings (one row, Title = "Current")

WeightSA, WeightBP, WeightSV, WeightCX, WeightRR, HighThreshold, MediumThreshold (Number), Categories (Text, `|` separated).

## Differences from `database_schema.sql` (to agree with Noman)

| Item | `database_schema.sql` | Built app and lists |
|---|---|---|
| Stage names | Submitted, Under Triage, Backlog, In Delivery, Completed, Rejected | New Requests, Triaged/Backlog, In Delivery, Completed, Deferred, Rejected, Needs information |
| Scoring | Sum of five scores, 5 to 25; High >= 20, Medium 14 to 19 | Weighted 0 to 100 (weights in Triage_Settings); High >= 75, Medium 50 to 74 |
| Triage data | Separate Triage_Assessment table | Score columns on Opportunity_Intake |
| Benefits | Separate Benefits_Log table | Estimated and verified columns on Opportunity_Intake |
| Data flag | One GDPRFinancialFlag | Two flags: PersonalDataGDPR and FinancialData (needed for DEF-01) |
| Business area values | Estates, IT/Digital, Legal, ... | Department dropdown in the app |

WeeklyHoursSpent has the same name in both.
