

Every Penetration Test begins with gathering information. Since the IP Address is already given, I used this Nmap command to conduct a scan on the network:

nmap -Pn -sV -sC 10.10.55.206

which gave me these results:

Nmap scan report for 10.10.55.206

Host is up (0.11s latency).

Not shown: 998 filtered tcp ports (no-response)

PORT STATE SERVICE VERSION

80/tcp open http Microsoft IIS httpd 10.0 |_http-server-header: Microsoft-IIS/10.0

| http-methods: |_ Potentially risky methods: TRACE

|_http-title: IIS Windows Server

3389/tcp open ms-wbt-server Microsoft Terminal Services |_ssl-date: 2025-01-04T13:10:23+00:00; +1s from scanner time.

| rdp-ntlm-info: | Target_Name: RETROWEB

| NetBIOS_Domain_Name: RETROWEB | NetBIOS_Computer_Name: RETROWEB

| DNS_Domain_Name: RetroWeb | DNS_Computer_Name: RetroWeb

| Product_Version: 10.0.14393 |_ System_Time: 2025-01-04T13:10:18+00:00

| ssl-cert: Subject: commonName=RetroWeb | Not valid before: 2025-01-03T12:31:19

|_Not valid after: 2025-07-05T12:31:19 Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

It looks like it runs a simple HTTP server (port 80), as well as RDP (port 3389), which allows for remote interaction with the desktop environment. We currently don’t have any information regarding the RDP protocol, so let’s head to the web server.
