PowerShell Script Block Logging Detection (Event ID 4104)

This project demonstrates how Windows PowerShell Script Block Logging can detect hidden or encoded PowerShell activity. Attackers often run PowerShell with Base64-encoded commands to hide their actions, but Event ID 4104 reveals the decoded script, user, timestamp, and execution context.

What This Project Shows
Detection of encoded PowerShell commands

A harmless PowerShell command (Invoke-WebRequest http://example.com) was encoded into Base64 and executed with:

powershell.exe -enc <Base64Payload>


PowerShell Script Block Logging automatically decoded the command and logged it in Event ID 4104.

Realistic attacker behavior

The activity simulates how malware and red-team tools hide commands.
Script Block Logging exposes this behavior so defenders can detect it early.

SOC-relevant analysis

Event 4104 logs include:

The decoded malicious-style script

ScriptBlock ID

User account responsible

Timestamp

Execution context

PowerShell details

This mirrors real-world detection workflows used by SOC analysts.

Artifacts Included

screenshots/4104-malicious-scriptblock.png
Shows the decoded PowerShell command captured by Script Block Logging

DetectionNotes.md
Step-by-step explanation and analysis of the event

Why This Matters in Cybersecurity

PowerShell is a major attack vector because:

It already exists on all Windows systems

It supports fileless attacks

Commands can be hidden or encoded

Malware frequently abuses it

Script Block Logging (Event ID 4104) gives defenders visibility into:

Malicious or suspicious PowerShell commands

Encoded payloads

Fileless malware

Privilege escalation scripts

Lateral movement

Reconnaissance actions

This project demonstrates the ability to detect attacker activity early, even when it’s encoded.

Skills Demonstrated

PowerShell log analysis

Script Block Logging configuration

Event ID 4104 hunting

Identifying suspicious/encoded commands

Detection engineering fundamentals

Documentation & reporting

GitHub project structuring
