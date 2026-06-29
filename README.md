# Dynamic Swap Space Management

Automatically creates and removes swap files based on usage — preventing out-of-memory situations without permanently consuming disk space.

## How It Works

- A systemd timer runs every 60 seconds
- If swap usage ≥ 90% → creates a new 2GB swap file and activates it
- If swap usage ≤ 30% → removes the last dynamic swap file
- Multiple swap files can stack up (swapfile-1, swapfile-2, ...) if memory pressure continues
- All actions are logged to syslog

## Files

| File | Purpose |
|------|---------|
| `/usr/local/bin/dynamic-swap.sh` | Main script |
| `/etc/systemd/system/dynamic-swap.service` | Systemd oneshot service |
| `/etc/systemd/system/dynamic-swap.timer` | Runs the service every 60s |
| `/var/swap/` | Directory for dynamic swap files |

## Installation

```bash
# Copy the script
sudo cp dynamic-swap.sh /usr/local/bin/
sudo chmod +x /usr/local/bin/dynamic-swap.sh

# Copy systemd units
sudo cp dynamic-swap.service /etc/systemd/system/
sudo cp dynamic-swap.timer /etc/systemd/system/

# Create swap directory
sudo mkdir -p /var/swap

# Enable and start
sudo systemctl daemon-reload
sudo systemctl enable --now dynamic-swap.timer
```

## Usage

```bash
# Check timer status
sudo systemctl status dynamic-swap.timer

# View logs
journalctl -t dynamic-swap

# Run manually
sudo /usr/local/bin/dynamic-swap.sh

# List active dynamic swap files
ls -lh /var/swap/
```

## Configuration

Edit `/usr/local/bin/dynamic-swap.sh` to customize:

| Variable | Default | Description |
|----------|---------|-------------|
| `SWAP_SIZE` | `2G` | Size of each dynamic swap file |
| `THRESHOLD_HIGH` | `90` | Usage % to trigger swap creation |
| `THRESHOLD_LOW` | `30` | Usage % to trigger swap removal |
| `SWAP_DIR` | `/var/swap` | Where swap files are stored |

## License

MIT
