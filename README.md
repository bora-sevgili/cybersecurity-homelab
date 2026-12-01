# cybersecurity-homelab

## Project roadmap

**2 of 10 milestones complete (20%)**  
`██::::::::`

**Next milestone:** 3 — Development infrastructure

| # | Milestone | Your status |
|---|---|---|
| 1 | **Home lab preparation** | **Complete.** You backed up your files, replaced Windows with Debian 13, booted from internal storage, and verified administrator access. |
| 2 | **Secure server foundation** | **Complete.** Verified private SSH access after reboot, tested access restrictions, ran an unattended-update dry run, and restored the firewall and SSH configuration files from a checksum-verified backup. |
| 3 | Development infrastructure | Planned. Set up the private app repository, development environment, database, and configuration management. |
| 4 | Academic assistant MVP | Planned. Build login, courses, document uploads, source-referenced notes, and confirmed academic deadlines. |
| 5 | Application expansion | Planned. Add flashcards, practice exams, reminders, progress tracking, and adaptive study plans. |
| 6 | Application security | Planned. Verify user isolation, authentication, upload handling, API controls, and AI data boundaries. |
| 7 | Controlled security assessment | Planned. Assess the private application with synthetic data, document findings, remediate, and retest. |
| 8 | Defensive security operations | Planned. Practise log investigation, detection, incident response, and recovery. |
| 9 | DevSecOps and governance | Planned. Add CI checks, dependency and secret scanning, risk tracking, and audit evidence. |
| 10 | Professional portfolio | Planned as the final deliverable. Your installation and access tests already provide material for the first case study. |


I am a CyberSecurity Engineering student at Taltech. I am building this lab reposity to get hands-on experience, and I am using it for documentation of my progress. 

### Current Devices

>  Laptop: ASUS Zenbook

> 2nd Laptop: Samsung Galaxy Book

### Current Limitations

#### Hardware constraints
The Samsung Galaxy Book has 4 GB of RAM and an Intel Core m3-7Y30 processor. Have to design the lab around a lightweight application stack and one document-processing job at a time.


## Checkpoint 1 & 2

I replaced Windows on my 2nd Laptop with Debian 13 and set it up as a development server in a public network. My goal was to administer it from my Laptop while keeping SSH closed on the open network. After reboot, I traced an SSH timeout to an interface-name mismatch in my saved firewall rule and corrected it. Then I tested three cases:

| Test | Observed result |
|---|---|
| Open a fresh SSH session from the Laptop over Tailscale after reboot | Logged in successfully using my key. |
| Attempt SSH from the Zenbook with public-key authentication disabled | The server denied the login. |
| Connect to TCP port 22 on the Debian device's public Wi-Fi IPv4 address | The connection failed from the tested Asus. |
| Run an unattended-upgrade simulation | Debian security updates were eligible. No packages needed upgrading during the test. |
| Restore the firewall and SSH configuration files on the Laptop | The backup archive’s SHA-256 hash matched, and both files were extracted and checked. |


### Current limitations
Samsung’s internal drive is unencrypted. During the network checks, the dorm interface had no global IPv6 address, so direct IPv6 reachability remains untested.
