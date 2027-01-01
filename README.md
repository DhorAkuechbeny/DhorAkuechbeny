# Hi, I'm Dhor Akuechbeny 👋

**IT Support & Networking | BCIT TSP Student | Aspiring Cybersecurity & Digital Forensics Professional**

I'm a Technology Support Professional student at the British Columbia Institute of Technology (BCIT), with nearly two years of experience supporting students and staff at Naicouba Institute of Technology (NIT).

During my time at NIT, I maintained 50 classroom computers, supported 132 students and managed the institute's Starlink internet connection. These experiences strengthened my interest in troubleshooting and understanding how computer systems and networks operate.

At BCIT, I'm expanding my practical knowledge through hands-on projects involving Windows, Linux, virtualization, networking and network security.

I've always enjoyed figuring out why something isn't working, finding a solution and understanding how to prevent the problem from happening again.

My long-term goal is to pursue a career in cybersecurity and digital forensics. Through this portfolio, I document my projects, the challenges I encounter, the solutions I implement and the lessons I learn along the way.

## Technical skills

| Area | Tools and tasks |
| --- | --- |
| Desktop support | Windows 11, Ubuntu, driver installation, RAM and SSD replacement |
| Systems administration | PowerShell, SSH, Remote Desktop, user accounts and permissions |
| Networking | TCP/IP, DHCP, DNS, pfSense, OpenVPN and Wireshark |
| Virtualization | Hyper-V, VirtualBox, virtual switches, snapshots and recovery |

## Featured BCIT projects

### Networking final project - Sharing files over a VPN

I could ping my Ubuntu server from Windows over OpenVPN, but I couldn't open the Samba share. I traced the problem to the firewall rules. The rule I had added for the local network didn't cover traffic arriving through the VPN.

I added a pfSense rule that allowed the Windows VPN client to reach the server on TCP 445. I edited a file in Notepad, reopened it on Ubuntu and saw the line I'd added. I also confirmed that Samba denied anonymous access.

### Windows remote management - Troubleshooting an access error

Remote Desktop worked, but Event Viewer returned **Access is denied**. I found a successful network logon in the Security log and checked the account's group membership. After I added the account to Event Log Readers, I retrieved event 7040 with `wevtutil` and confirmed it in Event Viewer.

### Storage Spaces - Recovering from a simulated disk failure

I disconnected one of three virtual disks in a parity pool. My test file still opened, but the pool remained degraded after the first repair. I identified the missing disk, marked it as retired and ran the repair again. Windows reported the pool as healthy, and I reopened the file to check its contents.

## Professional experience

**Naicouba Institute of Technology**  
Finance & Executive Assistant / Instructor's Assistant | December 2023 - October 2025

- Helped students access Canvas and join online classes, answering questions in person, by phone and by email.
- Led training sessions on Canvas, Zoom and Google Meet.
- Set up Starlink internet and issued about 10 Wi-Fi vouchers a day.
- Serviced classroom computers every two weeks, installed Windows and drivers, and replaced RAM, SSDs and batteries as needed.
- Supervised 8 staff members and coordinated daily operations.

**KAI Printers Cyber Café** | Kenya  
Volunteer Assistant | April 2019 - October 2020

I walked customers through online applications and helped them format, scan and print documents.

## Education and current learning

- **BCIT** | Technology Support Professional Certificate, expected June 2027
- **BYU-Pathway Worldwide** | PathwayConnect Certificate of Completion, June 2024

I'm preparing for the CompTIA Network+ exam (N10-009). My long-term goal is to work in cybersecurity and digital forensics.

[Connect with me on LinkedIn](https://www.linkedin.com/in/dhorakuechbeny)
