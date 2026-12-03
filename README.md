# DNS Resolution Failure and Response-Time Investigation

## 1. Project Overview

**Student Name:** Manasvi Avinash Gaikwad  
**Class:** SY BSc IT  
**Track:** Cyber Security – Network Security & Incident Management

This project investigates DNS resolution behaviour using Wireshark and documents the investigation and incident lifecycle using ServiceNow.

## 2. Environment

- Operating System: Windows 11
- Network: Personal Wi-Fi connection
- Network Analysis Tool: Wireshark
- Incident Management Tool: ServiceNow Personal Developer Instance
- DNS Testing: Windows Command Prompt

## 3. Network Traffic Analysis

Network traffic was captured using Wireshark on the active Wi-Fi interface.

### Display Filters and Observations

| Wireshark Filter | Packets Displayed |
|---|---:|
| `dns` | 78 |
| `ip` | 3,955 |
| `tcp` | 3,095 |
| `dns.flags.rcode != 0` | 8 |

### IP Address Observations

- Laptop IP address: `192.168.1.34`
- Another observed local IP address: `192.168.1.36`

### TCP Traffic Observation

One observed TCP packet contained:

- Source IP: `192.168.1.36`
- Destination IP: `192.168.1.34`
- Source Port: `56678`
- Destination Port: `8009`
- TCP Payload Length: `0`

### DNS Testing

The following commands were executed in Windows Command Prompt:

```cmd
nslookup google.com
nslookup example.com
```

Both domain lookups returned successful DNS responses.

The Wireshark capture also contained DNS responses with non-zero response codes, including a "No such name" response.

## 4. Investigation Findings

The controlled DNS tests for `google.com` and `example.com` were successful. A persistent DNS resolution failure was not reproduced during testing.

Additional DNS responses with non-zero response codes were observed and recorded for investigation.

## 5. ServiceNow Incident Details

| Field | Recorded Value |
|---|---|
| Incident Number | INC0010001 |
| Category | Network |
| Impact | 2 – Medium |
| Urgency | 3 – Low |
| Assignment Group | Service Desk |
| Final State | Resolved |

### Incident Investigation

The incident was created in ServiceNow to document the DNS investigation.

Wireshark findings, DNS testing results and network traffic observations were recorded in the incident's Work Notes.

### Resolution

The controlled DNS tests for `google.com` and `example.com` returned successful responses. No persistent DNS resolution failure was reproduced during testing. The investigation was documented and the incident was marked as Resolved.

## 6. Conclusion

This project demonstrates network traffic capture and analysis using Wireshark, DNS testing through Windows Command Prompt, and incident documentation and resolution using ServiceNow.

## 7. Screenshots and Evidence

Screenshots of the following activities will be included:

- Wireshark DNS traffic analysis
- Wireshark IP traffic analysis
- Wireshark TCP traffic analysis
- ServiceNow incident details
- ServiceNow Work Notes
- ServiceNow incident resolution

## 8. Project Demonstration Video

Google Drive Link: https://drive.google.com/file/d/1vBjK1lMeeREoh5K9Z6cS8jo8uhslst0R/view?usp=sharing
