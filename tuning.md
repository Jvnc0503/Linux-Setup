# Tuning Tools

## LACT
```bash
pikman update && pikman install lact

# Enable and Start the Background Daemon
sudo systemctl enable --now lactd
```
## CPU Frequency limit
```bash
# Install cpupower
pikman install linux-cpupower

# Create the Systemd Service File
sudo nano /etc/systemd/system/cpupower-cap.service


# Reload Systemd, Enable, and Start the Service
sudo systemctl daemon-reload
sudo systemctl enable --now cpupower-cap.service

# Verify the Hardware Frequency Limit
cpupower frequency-info
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_max_freq
```
## SCX Scheduler
Using Pika's native gaming performance daemon `falcond`

1. Open the configuration file with root privileges:

```bash
sudo nano /etc/falcond/config.conf
```

2. Update the scx_sched and scx_sched_props lines. For example, to use bpfland with default settings:

```toml
enable_performance_mode = true
scx_sched = bpfland
scx_sched_props = default
vcache_mode = none
profile_mode = none
```

3. Restart the falcond service

```bash
sudo systemctl restart falcond
```
