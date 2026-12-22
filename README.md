# SOC Lab Notes



Hands-on practice in log analysis, network troubleshooting and security monitoring as I build my skills for a SOC analyst role.


# Wireshark — Tracing a DNS lookup

## Objective

Capture a DNS lookup and verify the result against `nslookup`.

## Investigation

I ran `nslookup` for `www.explosiveape.com` while capturing traffic in Wireshark. I used the display filter `dns.qry.name == "www.explosiveape.com"` to isolate the DNS traffic. I confirmed the query went to UDP destination port 53 and matched the A query to its reply using transaction ID `0x0006`.

## Result

The A reply returned `144.208.79.224`, which matched the IPv4 address shown by `nslookup`. I also saw a separate AAAA query asking for an IPv6 address.
## Labs



- \[Splunk Enterprise — Investigating an update timeout](labs/splunk-log-investigation.md) — Used SPL to filter internal logs, inspect an error and check whether it recurred.


- [Wireshark — Tracing a DNS lookup](labs/wireshark-dns-investigation.md) — Captured a DNS query and reply, checked UDP port 53 and verified the result against `nslookup`.
