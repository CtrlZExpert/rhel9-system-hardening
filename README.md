# 🛡️ RHEL 9 System Hardening Project

This project shows how I secured a Red Hat Enterprise Linux 9 virtual machine using SSH keys, SELinux, firewalld, and Fail2ban.  
Each step includes screenshots and commands I actually ran inside my VM.

---

## 📸 Screenshots

| Task | Screenshot |
|------|-------------|
| Disable Unused Services | ![disable-service](screenshots/disable-service.png) |
| Disable Password Authentication | ![password-authenication](screenshots/password-authenication.png) |
| SSH Key Generation | ![sshkey-gen](screenshots/sshkey-gen.png) |
| Remote SSH Login | ![remote-login-ssh](screenshots/remote-login-ssh.png) |
| SSH Daemon Status | ![sshd-status](screenshots/sshd-status.png) |
| SELinux Status | ![sestatus](screenshots/sestatus.png) |
| Firewall Status | ![firewall-status](screenshots/firewall-status.png) |
| Firewall Rules | ![firewall-list-all](screenshots/firewall-list-all.png) |
| Fail2ban Jail Configuration | ![jail-local](screenshots/jail-local.png) |
| Fail2ban Service Status | ![fail2ban-status](screenshots/fail2ban-status.png) |
| Fail2ban Client Output | ![fail2banclient-status](screenshots/fail2banclient-status.png) |

---

## 🧠 Why I Did It

I built this project to learn how to **secure a Linux system properly** — not just install packages.  
I wanted to understand how system services, network access, and security tools work together in a real environment.  
Doing each step manually helped me learn how to troubleshoot, check logs, and strengthen my command-line skills.

---

## 📘 What I Learned

- How to set up **SSH key authentication** and disable password logins  
- How **SELinux** enforces access control policies  
- How to manage network access using **firewalld**  
- How to install and configure **Fail2ban** to prevent brute-force attacks  
- How to identify and **disable unused services** safely  
- Why defense-in-depth is critical for system hardening  

---

## 📂 Documentation

| Folder | Description |
|---------|--------------|
| [`instructions/`](instructions) | Step-by-step guides for configuring SSH, SELinux, firewalld, Fail2ban, and disabling services. |
| [`tips/`](tips) | Extra info and best practices for RHEL 9 hardening, including Fail2ban installation from EPEL. |

### Key Guides

- [01-SSH Hardening](instructions/01-ssh-hardening.md)  
- [02-SELinux](instructions/02-selinux.md)  
- [03-Firewalld](instructions/03-firewalld.md)  
- [04-Fail2ban](instructions/04-fail2ban.md)  
- [05-Disable Services](instructions/05-disable-services.md)

### Helpful Tips

- [Fail2ban on RHEL 9](tips/fail2ban-on-rhel.md)  
- [Security Best Practices](tips/security-best-practices.md)

---

## 🧰 Tools Used

- RHEL 9 (Virtual Machine on Virt-Manager)  
- SSH Keys (ed25519)  
- SELinux  
- Firewalld  
- Fail2ban  
- Systemctl and journalctl for service management and logging  

---

## 🧾 Project Summary

This project walks through the essential steps to harden a RHEL 9 system for secure remote access.  
Each component adds a layer of protection to reduce attack surfaces and improve system integrity.

---

## 🚀 Next Steps

- Automate some steps using Ansible or Bash scripting  
- Experiment with custom Fail2ban filters  
- Explore monitoring with auditd or journald  

---

**Created by:** Vernett M. Cartwright  
*Junior Linux Administrator in training | RHCSA Prep | Golang Enthusiast*

