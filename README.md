# VAPT-Project
Vulnerability Assessment & Penetration Testing on DVWA (lab only).

## Project Overview
- Objective: Identify vulnerabilities in a simulated DVWA environment and demonstrate testing using Nmap, Burp Suite, Metasploit, Nessus, and sqlmap.
- Author: Ashwini Anil Malvi
- Date: September 15, 2025

## Folder Structure
- scans/              : Nmap & Nessus outputs
- exploits/           : PoC and exploitation notes
- screenshots/        : Evidence screenshots (place your images here)
- VAPT_Report.pdf     : Final report (editable)
- README.md           : This file

## How to reproduce (lab)
1. Setup two VMs: Kali (attacker) and target VM (DVWA or Metasploitable).
2. Ensure both VMs are on the same internal/host-only network.
3. From Kali run:
   - nmap -sC -sV -oN scans/nmap_scan.txt <TARGET_IP>
   - Use Burp Suite as proxy and test inputs.
   - Use sqlmap to verify SQLi: sqlmap -u "<URL>" --batch --dbs
4. Run Nessus scan for automated vulnerability discovery (optional).
5. Document findings and put screenshots in /screenshots.

## Important Notes
- ONLY perform testing in a controlled lab with permission.
- Do NOT test real websites without explicit authorization.

## Files included (sample/demo)
- scans/nmap_scan.txt       : Example Nmap output
- exploits/sql_injection.txt: Example PoC for SQLi
- exploits/xss_test.txt     : Example PoC for XSS
- VAPT_Report.pdf           : Report generated (edit & include your screenshots)
