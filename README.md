# Linux Permissions and Hardening Lab
InternCircle | Cybersecurity | Project 05

A lab done inside my own VirtualBox VM: Linux users, groups and file
permissions, a UFW firewall and basic SSH hardening.

## Environment
- Host: [your OS]
- VM: Ubuntu [version] in VirtualBox, [RAM] GB RAM, [disk] GB disk
- Snapshots taken before updates, firewall and SSH changes

## Contents
- Linux_Hardening_Lab_Report.pdf: full report with commands and results
- screenshots/: permissions, firewall status and SSH settings

## What I did
- Updated the system with apt
- Created users student and visitor and the group lab
- Practised permissions 600, 640, 755 and 770 and tested access as
  different users
- Reviewed running services and listening ports
- Set UFW to deny incoming by default and allow SSH
- Disabled root login and password login for SSH (after testing key login)

## Key results
| Test | Result |
|---|---|
| [student reads team.txt] | [your result] |
| [visitor reads team.txt] | [your result] |
| [UFW status] | [your result] |

## Lessons learned
1. [Your own lesson]
2. [Your own lesson]
3. [Your own lesson]

## Safety notes
- All work was done only inside my own VM.
- No private keys, passwords or real IP addresses are in this repository.
