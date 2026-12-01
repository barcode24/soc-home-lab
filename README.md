# SOC Home Lab – End-to-End Project
## Building a Basic SOC Environment Using Wazuh, Ubuntu, and Kali Linux

### 1. Project Overview

This project demonstrates the deployment of a basic Security Operations Center (SOC) home lab using VirtualBox, Wazuh SIEM, Ubuntu Linux, and Kali Linux.

The objective was to simulate a controlled security event, collect endpoint logs, detect suspicious SSH authentication activity, investigate the generated alerts, and document the findings.

The project focuses on fundamental SOC Level 1 skills, including:

- SIEM deployment and configuration
- Endpoint monitoring
- Network reconnaissance
- SSH service discovery
- Authentication event monitoring
- Security alert investigation
- MITRE ATT&CK mapping
- Incident reporting

---

### 2. Lab Environment

The lab was built using Oracle VirtualBox with an isolated Host-only network and NAT connectivity.

| Machine | Role | IP Address |
|---|---|---|
| Wazuh Server | SIEM Server | 192.168.56.101 |
| Ubuntu | Victim / Monitored Endpoint | 192.168.56.104 |
| Kali Linux | Attacker / Testing Machine | 192.168.56.106 |

**Network Configuration:**
- NAT adapter for internet connectivity.
- Host-only adapter for communication between lab machines.
- No Bridged networking was used.
Note: The Ubuntu machine initially had the IP address 192.168.56.103. After the network configuration changed, it received a new IP address: 192.168.56.104. I updated the lab configuration and continued using the new IP address.
---

### 3. Wazuh SIEM Deployment

The first step was deploying the Wazuh pre-built virtual machine.

After deployment, I verified that the main Wazuh services were running:

- wazuh-dashboard
- wazuh-indexer
- wazuh-manager

The installed Wazuh version was:

`4.14.11`

I accessed the Wazuh dashboard and confirmed that the SIEM environment was operational.


![Wazuh Dashboard](screenshots/wazuh-dashboard.png)
---

### 4. Ubuntu Endpoint Preparation

I prepared an Ubuntu virtual machine to act as the monitored endpoint.

I verified its network connectivity and confirmed communication with the Wazuh server.

The Ubuntu endpoint was configured with:

- Ubuntu Linux
- Hostname: `lab`
- IP Address: `192.168.56.104`

I also installed the OpenSSH server to enable SSH connectivity for the lab exercise.


![OpenSSH Installation](screenshots/openssh-installation.png)
---

### 5. Wazuh Agent Installation and Enrollment

I installed the Wazuh agent on the Ubuntu endpoint using the official Wazuh APT repository.

The agent was configured to communicate with the Wazuh server at:

`192.168.56.101`

I registered the endpoint using:

```bash
sudo /var/ossec/bin/agent-auth -m 192.168.56.101
```

The registration process returned:

`INFO: Valid key received`

I then enabled and started the Wazuh agent:

```bash
sudo systemctl enable --now wazuh-agent
```

I verified that the service was running and confirmed that the endpoint appeared as **Active** in the Wazuh dashboard.


![Agent Service Status](screenshots/agent-service-status.png)  

![Agent Active in Dashboard](screenshots/agent-active-in-dashboard.png)

---

### 6. Network Connectivity Testing

I tested connectivity between Kali Linux and the Ubuntu endpoint.

From Kali Linux:

```bash
ping 192.168.56.104
```

The test was successful, confirming communication between the two virtual machines over the Host-only network.


![Ubuntu to Wazuh Ping](screenshots/ubuntu-to-wazuh-ping.png) 

![Wazuh to Ubuntu Ping](screenshots/wazuh-to-ubuntu-ping.png)

---

### 7. SSH Service Discovery Using Nmap

I performed a service discovery scan against the Ubuntu endpoint using Nmap.

Command:

```bash
sudo nmap -sV -Pn 192.168.56.104
```

The scan identified:

- Port: `22/tcp`
- State: `open`
- Service: `SSH`
- Version: `OpenSSH 10.2p1 Ubuntu 2ubuntu3.8`

The scan confirmed that the SSH service was accessible on the Ubuntu endpoint.

![Nmap SSH Scan](screenshots/nmap-ssh-scan.png) 

![SSH Service Status](screenshots/ssh-service-status.png)

---

### 8. SSH Security Configuration Assessment

I reviewed the effective SSH server configuration using:

```bash
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|maxauthtries'
```

The observed configuration was:

```text
maxauthtries 6
permitrootlogin prohibit-password
passwordauthentication yes
```

**Findings:**

- `PasswordAuthentication yes`: Password-based SSH authentication is enabled.
- `PermitRootLogin prohibit-password`: Root password authentication is prohibited.
- `MaxAuthTries 6`: The maximum number of authentication attempts per connection is six.

This assessment identified password-based authentication as an area worth reviewing and monitoring.


![SSH Configuration](screenshots/ssh-configuration.png)


---

### 9. Test Account Preparation

I created a dedicated test account on Ubuntu:

```bash
sudo adduser soc-test
```

This account was used for the controlled SSH authentication test.

A dedicated lab account helped keep the exercise separate from normal user accounts.


![Test Account Creation](screenshots/test-account-creation.png)

---

### 10. SSH Authentication Failure Simulation

I used Kali Linux to simulate failed SSH authentication attempts against the Ubuntu endpoint.

Command:

```bash
ssh soc-test@192.168.56.104
```

I entered an intentionally incorrect password for the test account.

The SSH client returned an authentication failure message.

This generated authentication failure events on the Ubuntu endpoint.

---

### 11. Log Investigation on Ubuntu

I reviewed SSH service logs on Ubuntu using:

```bash
sudo journalctl -u ssh --since "10 minutes ago"
```

The authentication failure was recorded in the system logs.

The relevant log entry was:

```text
Failed password for soc-test from 192.168.56.106 port 43668 ssh2
```

This confirmed that the failed SSH authentication event was logged by the endpoint.


![SSH Log Investigation](screenshots/ssh-log-investigation.png)

---

### 12. Wazuh Alert Detection and Analysis

I accessed the Wazuh dashboard and investigated the generated security event.

Wazuh successfully detected the SSH authentication failure.

**Alert Details:**

| Field | Value |
|---|---|
| Agent Name | lab |
| Agent ID | 001 |
| Agent IP | 192.168.56.104 |
| Source IP | 192.168.56.106 |
| Target User | soc-test |
| Decoder | sshd |
| Rule ID | 5760 |
| Rule Description | sshd: authentication failed. |
| Severity Level | 5 |
| Rule Fired Times | 3 |
| Log Location | journald |

**Captured Event:**

```text
Nov 28 07:00:56 lab sshd-session[18538]:
Failed password for soc-test from 192.168.56.106 port 43668 ssh2

```

The alert confirmed that Wazuh successfully collected and analyzed the SSH authentication event.


![SSH Failed Login Alert](screenshots/ssh-failed-login-alert.png) 

![Wazuh Security Events](screenshots/wazuh-security-events.png)

---

### 13. MITRE ATT&CK Mapping

The Wazuh alert included the following MITRE ATT&CK mappings:

| Technique ID | Technique | Tactic |
|---|---|---|
| T1110.001 | Password Guessing | Credential Access |
| T1021.004 | SSH | Lateral Movement |

These mappings helped classify the observed activity within the MITRE ATT&CK framework.

---

### 14. Threat Hunting Findings

The investigation identified the following:

1. Kali Linux (`192.168.56.106`) was the source of the SSH authentication attempts.
2. Ubuntu (`192.168.56.104`) was the targeted endpoint.
3. The targeted account was `soc-test`.
4. SSH authentication failed.
5. Ubuntu recorded the authentication failure in its logs.
6. Wazuh generated an alert using Rule ID `5760`.
7. The alert was associated with password guessing and SSH techniques.

**Investigation Assessment:**

The observed activity was consistent with the controlled SSH authentication failure simulation conducted in the isolated lab.

The collected evidence confirmed successful event collection and SIEM detection.

The evidence did not establish successful access, account compromise, or activity beyond the controlled test.

---

### 15. Security Recommendations

Based on the investigation, the following defensive recommendations were identified:

- Monitor repeated SSH authentication failures.
- Review suspicious source IP addresses.
- Restrict SSH access to trusted systems where practical.
- Consider using SSH key-based authentication.
- Review password-based SSH authentication settings.
- Continue monitoring authentication events through Wazuh.

---

### 16. Project Outcome

The project successfully demonstrated the following SOC Level 1 activities:

- Deploying a SIEM platform.
- Installing and enrolling an endpoint agent.
- Monitoring endpoint security logs.
- Performing basic network reconnaissance.
- Identifying an exposed SSH service.
- Reviewing SSH security configuration.
- Simulating failed authentication attempts.
- Investigating authentication logs.
- Analyzing Wazuh security alerts.
- Mapping detected activity to MITRE ATT&CK.
- Documenting investigation findings.

**Final Result:**

Successfully built a basic SOC home lab and validated Wazuh's ability to detect and record failed SSH authentication attempts from a Kali Linux virtual machine against a monitored Ubuntu endpoint.

---

### 17. Project Evidence

```text
soc-home-lab/
├── README.md
├── screenshots/
│   ├── wazuh-dashboard.png
│   ├── openssh-installation.png
│   ├── agent-service-status.png
│   ├── agent-active-in-dashboard.png
│   ├── ubuntu-to-wazuh-ping.png
│   ├── wazuh-to-ubuntu-ping.png
│   ├── nmap-ssh-scan.png
│   ├── ssh-service-status.png
│   ├── ssh-configuration.png
│   ├── test-account-creation.png
│   ├── ssh-log-investigation.png
│   ├── ssh-failed-login-alert.png
│   └── wazuh-security-events.png
└── report/
    ├── ssh-authentication-investigation.md
    └── wazuh-threat-hunting-report.pdf
```

Only include screenshots that were actually captured.

---

### 18. Tools Used

- Oracle VirtualBox
- Wazuh SIEM
- Ubuntu Linux
- Kali Linux
- Nmap
- OpenSSH
- Linux system logs
- MITRE ATT&CK Framework

---

**Project Classification:** SOC Level 1 Home Lab  
**Project Focus:** SIEM Monitoring, SSH Authentication Detection, Alert Investigation, and Security Reporting  
**Environment:** Isolated Virtual Lab


## Disclaimer
This project was conducted in an isolated virtual lab environment. All IP addresses shown are lab IPs used for educational purposes only. The project was made public because it contains no real or sensitive IP addresses.
