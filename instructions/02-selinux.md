# SELinux Configuration

SELinux is an important layer of defense in RHEL 9.

## Step 1: Check Current Status
```bash
sestatus
```

You should see:
```
SELinux status:                 enabled
Current mode:                   enforcing
```

## Step 2: Enforce SELinux (if not already)
```bash
sudo setenforce 1
```

To make it permanent:
```bash
sudo nano /etc/selinux/config
```
Set:
```
SELINUX=enforcing
```
