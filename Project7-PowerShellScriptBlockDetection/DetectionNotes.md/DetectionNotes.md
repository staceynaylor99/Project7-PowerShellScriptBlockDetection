Detection Notes – PowerShell Script Block Logging (Event ID 4104)
Overview

This project shows how Windows PowerShell Script Block Logging records potentially dangerous commands. Attackers often hide their activity by using Base64-encoded PowerShell commands. Script Block Logging automatically decodes these commands and writes them into Event ID 4104, giving defenders visibility into suspicious activity.

How the Event Was Triggered

To simulate attacker behavior:

A harmless PowerShell command (Invoke-WebRequest http://example.com) was encoded in Base64.

PowerShell was launched with the -enc parameter to run the encoded payload.

Script Block Logging decoded and logged the command, showing exactly what ran.

This is a common pattern in malware and offensive security tools.

Key Findings from Event ID 4104

Event 4104 captured:

Decoded Script: It clearly showed
Invoke-WebRequest http://example.com

ScriptBlock ID: Unique identifier that helps track related activity.

User Account: The log shows which user executed the script.

Timestamp: Helps build a timeline of the activity.

Execution Context: Shows it was created by PowerShell running an encoded command.

This is the exact type of visibility defenders rely on to detect hidden PowerShell attacks.

Why This Matters in Cybersecurity

Attackers often use PowerShell because:

It is built into Windows

It’s powerful

It can be used without writing files to disk (fileless attacks)

Commands can be hidden inside Base64

Script Block Logging exposes this behavior, even when attackers try to hide it.

SOC analysts and detection engineers use this data to detect:

Malware execution

Fileless attacks

Hidden network calls

Privilege escalation scripts

Lateral movement tools

Any encoded PowerShell activity

This project demonstrates the ability to detect early-stage malicious behavior before it spreads.

Artifacts Included

4104-malicious-scriptblock.png – screenshot of decoded attacker-style command

DetectionNotes.md – documentation of findings