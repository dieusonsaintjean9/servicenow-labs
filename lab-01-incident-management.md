# Lab 01 – Incident Management Fundamentals
## Overview
This lab focuses on learning and practicing the incident management workflow in ServiceNow. The objective is to simulate how a Tier 1 Help Desk Analyst handles an IT issue reported by a user, from the initial report through investigation, escalation, and resolution.

The lab covers creating support groups, submitting an incident ticket, managing the ticket as Tier 1 support, escalating the issue to Tier 2 support when necessary, and properly resolving and closing the incident.
### Environment Details
- Platform: ServiceNow
- Release: Zurich
- Instance Type: Personal Developer Instance (PDI)
- Role Simulated: Tier 1 IT Support / Help Desk Analyst
# Phase 1 – Create Assignment Groups
The first step is to create assignment groups that represent different IT support teams within an organization. These groups help organize incidents and ensure that issues are assigned to the appropriate support team.
### Steps
1. Navigate to User Administration → Groups.
2. Click New.
3. Enter the name of the support group.
4. Save the group.
5. Repeat the process for each support group required for the lab.

Group 1

```text
Name: Service Desk Tier 1
Description: Frontline IT support team
```
Group 2
```text
Name: Messaging / Email Support
Description: Tier 2 team responsible for email systems
```
These groups simulate Tier 1 and Tier 2 ownership during the incident lifecycle.

These groups simulate Tier 1 and Tier 2 ownership during the incident lifecycle.
![Service Desk Tier 1](Service%20Desk%20Tier%201.png)
![Messaging / Email Support](Messaging%20%3A%20Email%20Support.png)


