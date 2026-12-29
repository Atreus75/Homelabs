# Homelab1
## Description
A cybersecurity lab focused on the reinforcement of pivoting skills. The main goal is to find the only flag in the network, called "flag.txt". Do not read further if you want to complete the challenge by your own.
## Architecture
This lab includes:
* a DVWA (Damn Vulnerable Web Application) container
* a vulnerable VSFTPD container
* an external network
* an internal network
<img width="337" height="211" alt="image" src="https://github.com/user-attachments/assets/8a3407e3-e610-4e31-abf0-8e4432c9b6b7" />
All you need to do is get inside the DVWA container and then take control of the VSFTPD container.
## Rules
* Do not use `docker` for anything unless `compose up`.
