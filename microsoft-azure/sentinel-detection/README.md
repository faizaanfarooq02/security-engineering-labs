[Overview]

This project documents my journey of engineering, implementing and tweaking Sentinel(SIEM) detection rules using Entra audit data, Log analytics and KQL.
I generated IAM activity in my Azure lab to test telemtry pipeline, detection logic and Sentinel incidents made from that logic.

[Environment]
-Entra ID / P2 License attained!
-Azure subscription
-Microsoft Sentinel
-KQL

[Architecture/dataflow]
Entra ID generates identity audit event > Entra diagnostic setting > "securitylogs" workspace > KQL investigation of the logs > Created an analytics rule in Sentinel using KQL to generate alerts and incidents from the events.
