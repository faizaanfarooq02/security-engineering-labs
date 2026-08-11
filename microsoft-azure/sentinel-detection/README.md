[Overview]

This project documents my journey of engineering, implementing and tweaking Sentinel(SIEM) detection rules using Entra audit data, Log analytics and KQL.
I generated IAM activity in my Azure lab to test telemtry pipeline, detection logic and Sentinel incidents made from that logic.

[Environment]
-Entra ID Free
-Azure subscription
-Microsoft Sentinel
-KQL

[Architecture/dataflow]
Entra ID generates identity audit event > Entra diagnostic setting > "securitylogs" workspace > KQL investigation of the logs > Created an analytics rule in Sentinel using KQL to generate alerts and incidents from the events.

[Objective]
-Detect repeated failed sign-ins, groups being added and other activities within the environment to engineer detection logic.
-Initially wanted to use SignInLogs table but was not able to as found out ont he troubleshooting section.

[Troubleshooting + findings/learning]
I intially thought AzureActivity contained all Azure and Entra ID activity but through documentation and forums and general fault finding and analysis I found this to be incorrect.

Through using KQL to go through logs on the environment I found out that:
AzureActivity = Azure control and resource management activity (example making a new resource group)
AuditLogs = Entra ID directory and IAM changes
SignInLogs = Contains authentication activity for the Entra ID environment

I found out the there were two distinct diagnostic settings that operate at different scopes. Azure = exports subscription activity
Entra = Identity audit events
Due to me not knowing this initially, I generated activity with Azure diagnostics being configured but not Entra ID.

Further research helped me identify that Entra ID P1 and P2 licenses are required for certain activities i.e SignInLogs ingestion into Sentinel, PIM...
I changed the project scope as a workaround instead of acquiring log analytics that were not supported by the current license.

[Revised scope/objective]
I changed the initial scope of detecting failed sign-ins to detecting additions to groups that were successful, this was done using the "AuditLogs" table.

Group membership changes that are unexpected could provide access to resources or administrative capabilities and should investigated.

[Detection Engineering]
I developed a KQL query that detects specifically successful 'Add member to group' operations, I then used it within a scheduled Sentinel rule.

Freq = 10 Minutes
Lookup period = 1 hour
Severity = Low 
Incident creation = enabled


[Testing]

Added test users within my environment to an Entra group and confirmed that the activity appeared in 'AuditLogs' table on the 'securitylogs' workspace > createdSentinel alerts > created two incidents on Sentinel.
This validates the complete process.

[Future Improvements]
As I expand on this lab and engineer powershell automation, PIM and create more complex detection for i.e privileged users, I need a P2 license which is what I will acquire for this home lab.
