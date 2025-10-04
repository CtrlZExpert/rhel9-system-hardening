# Fail2ban Setup on RHEL 9

Fail2ban protects against brute-force attacks.

## Step 1: Enable EPEL
```bash
sudo dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm -y
```

## Step 2: Install Fail2ban
```bash
sudo dnf install fail2ban -y
```

## Step 3: Enable and Start
```bash
sudo systemctl enable --now fail2ban
sudo systemctl status fail2ban
```

## Step 4: Configure SSH Jail
Create:
```bash
sudo nano /etc/fail2ban/jail.local
```
Add:
```
[sshd]
enabled = true
port = ssh
logpath = /var/log/secure
maxretry = 3
bantime = 600
```

Restart Fail2ban:
```bash
sudo systemctl restart fail2ban
```

Check status:
```bash
sudo fail2ban-client status sshd
```
