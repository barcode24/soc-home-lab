# SSH Authentication Failure – Alert Investigation

## What happened?
A failed SSH authentication attempt was recorded against the `soc-test`
account on the Ubuntu endpoint (`lab`).

## What triggered the alert?
Repeated "Failed password" entries in the sshd log, matched by Wazuh
rule 5760.

## Source IP
192.168.56.106 (Kali Linux)

## Target
192.168.56.104 (lab / Ubuntu endpoint), account `soc-test`

## Evidence
```text
Nov 28 07:00:56 lab sshd-session[18538]: Failed password for soc-test
from 192.168.56.106 port 43668 ssh2
```
Rule ID 5760, fired 3 times, Decoder: sshd.

## Severity
Level 5 (Low, per Wazuh classification).

## Verdict
Benign / Expected — activity is consistent with the controlled test
performed in this isolated lab. No evidence of successful access.

## Recommended Action
Continue monitoring; no containment needed since this was a controlled
test. In a production environment: review source IP reputation, and
enforce key-based SSH authentication instead of passwords.

## Escalation
No — contained within the lab exercise, single source, no successful
login.

## MITRE ATT&CK Mapping
| Technique ID | Technique | Tactic |
|---|---|---|
| T1110.001 | Password Guessing | Credential Access |
| T1021.004 | SSH | Lateral Movement |
