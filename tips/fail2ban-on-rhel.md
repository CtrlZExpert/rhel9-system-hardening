# Fail2ban on RHEL 9

Fail2ban is not included in RHEL 9's main repositories.  
You must enable EPEL (Extra Packages for Enterprise Linux) to install it.

## Steps
```bash
sudo dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm -y
sudo dnf install fail2ban -y
```

Then enable and start:
```bash
sudo systemctl enable --now fail2ban
```

Check status:
```bash
sudo fail2ban-client status sshd
```
