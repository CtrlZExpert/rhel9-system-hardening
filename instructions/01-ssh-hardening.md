# SSH Hardening (RHEL 9)

This guide explains how to secure SSH access on a RHEL 9 virtual machine.

## Step 1: Edit SSH Configuration
Open the SSH config file:
```bash
sudo nano /etc/ssh/sshd_config
```
Change or add these lines:
```
PasswordAuthentication no
PermitRootLogin no
```
Save and restart SSH:
```bash
sudo systemctl restart sshd
```

## Step 2: Generate SSH Key on Host
```bash
ssh-keygen -t ed25519 -C "rhel9-vm-key"
```
Then copy it to your VM:
```bash
ssh-copy-id user@<vm_ip_address>
```

## Step 3: Verify SSH Login
Try logging in with your key:
```bash
ssh user@<vm_ip_address>
```

✅ **Tip:** Always test before closing your current SSH session.
