# Disable Unnecessary Services

Turning off unused services reduces your system's attack surface.

## Common Services to Disable
```bash
sudo systemctl disable --now cockpit.socket
sudo systemctl disable --now avahi-daemon
sudo systemctl disable --now postfix
```

## Verify Disabled Services
```bash
systemctl list-unit-files --type=service --state=enabled
```

✅ **Tip:** Keep only what your server actually needs.
