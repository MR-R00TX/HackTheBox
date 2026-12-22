---
title: "HTB - Spindle"
aliases:
Spindle HTB Writeup
tags:
HTB
CTF
Linux
Langflow
LiteLLM
ONNX
Privilege-Escalation
platform: Hack The Box
difficulty: Easy
os: Linux
status: Solved
---
HTB - Spindle
> [!summary] Machine overview
> **Difficulty:** Easy  
> **Operating System:** Linux  
> **Main theme:** AI / LLM infrastructure  
> **Attack path:** Langflow RCE → Docker container → LiteLLM MCP command execution → host shell as `litellm` → ONNX custom operator loading → root.
1. Before starting
This write-up follows the Spindle walkthrough and the commands/output from my own completed session. The target IP can change when the HTB machine is restarted, so replace the example target and VPN IP if yours are different.
IP addresses used in my session
Name	Value	Meaning
Target IP (`RHOST`)	`10.129.9.252`	Spindle target
VPN IP (`LHOST`)	`10.10.14.248`	My Kali `tun0` address; reverse shells connect here
Hostname	`spindle.htb`	Virtual host used by the web service
Check your own VPN address on Kali:
```bash
ip -4 addr show tun0
```
In the output, find the address after `inet`. In my session it was `10.10.14.248`.
> [!warning] Important
> In every reverse-shell command below, `10.10.14.248` is **my** VPN IP. Replace it with your own `tun0` IP. Do not use the target IP for the reverse-shell callback.
Terminal names used in this write-up
Kali Terminal 1: scanning, editing files, and running the Langflow exploit.
Kali Terminal 2: Netcat listener for the `user` shell on port `4444`.
Kali Terminal 3: Netcat listener for the `litellm` shell on port `4445`.
Kali Terminal 4: Netcat listener for the root shell on port `4446`.
Remote shell: the shell received from the target. The prompt tells you which account/container you are in.
Keep each listener open in its own Kali terminal. A listener must be started before running the command that connects back to it.
---
