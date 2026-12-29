# Homelab1
## Description
A cybersecurity lab focused on the reinforcement of pivoting skills. The main goal is to find the only flag in the network, called "flag.txt". Do not read further if you want to complete the challenge by your own.
## Architecture
This lab includes:
* a DVWA (Damn Vulnerable Web Application) container
* a vulnerable VSFTPD container
* an external network
* an internal network<br>
<img width="462" height="298" alt="image" src="https://github.com/user-attachments/assets/1b160d71-32aa-4a87-ad08-d9037c5b7879" /><br>
All you need to do is get inside the DVWA container and then take control of the VSFTPD container.<br>

## Rules
* Do not use `docker` for anything unless `compose up`.
