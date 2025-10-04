# Security Best Practices for RHEL 9

1. Use SSH keys instead of passwords  
2. Keep SELinux in enforcing mode  
3. Use `firewalld` to allow only required services  
4. Install Fail2ban for SSH protection  
5. Disable unused services  
6. Keep the system updated:
```bash
sudo dnf update -y
```
7. Regularly check logs in `/var/log/secure`  
8. Never run as root unless required
