[Objective]
- Detect and alert for priviled PIM roles being activated between out of hours business times. Kept it for the weekday many enterprises have workers and IT staff that work on the weekend. OOH and on-call teams do exist so have taken this into consideration on the remediation plan.
[Troubleshooting + findings/learning + steps]
In order to assign PIM roles, a P2 license would be needed. The first step to troubleshooting is getting a P2 license as an investment into this lab and hom environment that I will be building. Which I attained.

After assigning P2 licenses to identities that I wanted to be priviliged. I then assigned test-1 identity to have eligibility to the "Security Administrator" PIM role, went on a incognito tab and logged into that identity to activate the role in which I then set the logical plan for the KQL query and Sentinel scan rules.

[Detection Engineering/Logic]
KQL Query:
- Set a list called "HighPrivilegeRoles" and input all "Administrator" roles I could see.
- Queried the AuditLogs table
- Queried against a specific time range ( 5 pm - 6am ) and set the local time to London
- Limited the search period to 24hrs/1 day as I set the scan daily on Sentinel
- Extracted the activated role and stored in RoleName
- Compared any activated role against HighPrivilegeRoles
- If activated role is located within HighPrivilegeRoles > it then checked what the OperationName was in which I set it to the wording Entra gives when a PIIM role is activated. (So that it doesn't start showing group addition)
- It extracts the identities' IP and UPN
- And outputs information that I believe to be important.

Freq: Daily
Period: Once a day
Trigger: 1 event individually
Grouping: 1 event individually
It runs at 8am daily to ensure this is fresh when SOC team looks into the incident and it is a couple of hours after the OOH timeframe.

Incident creation = enabled

[SOC / CSIRT Remediation Steps]
The SOC should first determine if the identity/user activated that role due to a legitimate reason. I.E ooh teams working on an emergency change, or on-call service desk getting a request to reset authentication.

Check sign in logs and determine if there are unusual inconsistencies in IP address, location etc.

Determine the impact it caused.

Contain the activity, disable the account, request to revoke priviliged access temporarily etc.

[Future Improvements]
Integrate automation into the lab using Graph Powershell

This is still ongoing! I have validated that the KQL query works but since it has not been 8am yet, the incident has still not been created in the SIEM.
