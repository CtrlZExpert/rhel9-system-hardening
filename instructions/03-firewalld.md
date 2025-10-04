# Firewalld Configuration

Firewalld controls network access for services.

## Step 1: Check if Firewalld is Running
```bash
sudo systemctl status firewalld
```

## Step 2: Enable and Start
```bash
sudo systemctl enable --now firewalld
```

## Step 3: Allow SSH and Web Ports
```bash
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

## Step 4: Verify
```bash
sudo firewall-cmd --list-all
```

✅ **Tip:** Only open the ports you need.
