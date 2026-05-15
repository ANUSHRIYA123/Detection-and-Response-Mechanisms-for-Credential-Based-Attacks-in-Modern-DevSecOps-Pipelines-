Credential-Based Attack Detection & Response in DevSecOps
📌 Project Overview

This project demonstrates the detection and mitigation of credential-based brute-force attacks in a controlled DevSecOps environment. A Dockerized Flask login application hosted on an Ubuntu Server is targeted using Hydra from a Kali Linux attacker machine. The project showcases attack simulation, logging, automated detection using Fail2Ban, firewall-based containment with UFW, and incident response practices.

🚀 Features
Dockerized Flask login application
Credential brute-force attack simulation using Hydra
Real-time login attempt logging
Automated IP banning with Fail2Ban
Firewall protection using UFW
Incident response workflow
MITRE ATT&CK mapping
Security hardening recommendations
🛠 Technologies Used
Ubuntu Server
Kali Linux
Docker & Docker Compose
Python Flask
Hydra
Fail2Ban
UFW Firewall
Linux Logging
🧩 Lab Architecture
Component	Role
Kali Linux VM	Attacker machine
Ubuntu Server VM	Target host
Docker Container	Flask login application
Fail2Ban	Attack detection & IP banning
UFW Firewall	Host-level protection
