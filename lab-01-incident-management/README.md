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
First, create assignment groups that represent different IT support teams within an organization. These groups help organize incidents and ensure that issues are assigned to the appropriate support team.
### Steps
1. Navigate to User Administration → Groups.
2. Click New.
3. Enter the name of the support group.
4. Save the group.
5. Repeat the process for each support group required for the lab.

Group 1

```
Name: Service Desk Tier 1
Description: Frontline IT support team
```
Group 2
```
Name: Messaging / Email Support
Description: Tier 2 team responsible for email systems

```
These groups simulate Tier 1 and Tier 2 ownership during the incident lifecycle.
![Service Desk Tier 1](Service%20Desk%20Tier%201.png)

![Service Desk Tier 1](./service-desk-tier-1.png)

![Messaging / Email Support](Messaging%20%3A%20Email%20Support.png)

# Phase 2 – Create a Test End User

Create a test user who will report an IT issue. This user will represent a regular employee who does not have administrative or IT permissions.

Navigate to User Administration → Users → New.

Enter the following information:

```text
Name: Darian Gonzalez
User ID: darian. gonzalez
Email: darian.gonzalez@testcorp.com
Password: Set a simple test password
Roles: None
```
![Create a Test End User](./create-test-end-user.png)


# Phase 3 – Create an Incident
Next, simulate a real help desk request by creating an incident for the test user.

Navigate to Incident → Create New.

Enter the following details:
```text
Caller: Jarvis Galas
Short description: Unable to access corporate email
Description: User reports Outlook is not loading, and webmail access is failing.
Category: Collaboration Tools
Impact: 2 - Medium
Urgency: 2 - Medium
```
Save the changes.

![Create an Incident](./create-incident.png)

# Phase 4 - Assign and Work the Incident (Tier1)
In this phase, simulate how a Tier 1 help desk analyst receives and investigates an incident.

Open the incident you just created and update the following fields:


```text
Assignment group: Service Desk Tier 1
State: In Progress
```

Add the following work note:

- Investigating email connectivity issue. Initial troubleshooting in progress.

Save the incident.

This step demonstrates how a Tier 1 support team takes ownership of an incident and begins troubleshooting the reported problem.

![Assign and Work the Incident](./assign-and-work-incident.png)

# Phase 5 – Escalate the Incident (Tier 2)
If the issue requires additional technical support, the Tier 1 team can escalate it to a specialized team.
Update the incident with the following information:


```text
Assignment group: Messaging / Email Support 
Impact: 1 - High
```

Keep the urgency unchanged.

Add the following work note:

- Issue appears to affect multiple users. Escalating to the Messaging team for further investigation.

Observe how ServiceNow automatically recalculates the priority based on the updated impact and existing urgency.

Save the changes.

![Escalate the Incident](./escalate-incident-tier-2.png)


# Phase 6 – Resolve and Close the Incident

In the final phase, simulate the Tier 2 team's resolution of the email issue.

Update the incident with the following details:


### Group 1

```text
State: Resolved 
Resolution Code: Solved (Permanent Fix or Workaround)
Resolution note: Restarted email services and restored user access.

```

Save the changes.

After the incident has been resolved, update its state to Closed and save again.

This completes the incident management lifecycle, from the initial report to final closure.


![Resolve and Close the Incident](./resolve-and-close-incident.png)

# Key Takeaways

In this lab, I learned how to use ServiceNow to create and manage IT support tickets. I practiced creating users, assigning incidents to support teams, adding work notes, and moving tickets from Tier 1 to Tier 2 support.
I also learned how incident priority is based on impact and urgency. This lab helped me understand how help desk teams track issues and collaborate to resolve problems.



