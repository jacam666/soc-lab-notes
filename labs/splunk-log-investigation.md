\# Splunk Enterprise — Investigating an update timeout



\## Objective



Practise reading Splunk logs and checking whether an error repeated.



\## Investigation



In a TryHackMe lab, I searched Splunk’s internal logs and found an `ApplicationUpdater` event showing that a connection to Splunk’s update service timed out. I ran this follow-up search to count matching events by host.



```spl

index=\_internal sourcetype=splunkd "ApplicationUpdater" "Connect Timeout"

| stats count by host

```



\## Result



I found one matching timeout for the host in the selected 24-hour window. The event showed that the connection timed out. The cause was unknown.



\## What I learned



I used an individual log entry to build a follow-up search and check whether the issue had repeated.

