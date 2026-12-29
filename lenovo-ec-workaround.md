# Lenovo EC Boost Timer Workaround

Workaround for Lenovo laptops where the Embedded Controller (EC) enforces a ~5-minute boost timer, throttling sustained power even under thermal headroom.

Cycling `/sys/firmware/acpi/platform_profile` (`balanced` $\rightarrow$ `performance`) invokes the `DYTC` ACPI method and resets the EC latch. This `systemd` service automates that cycle every **4.5 minutes (270 seconds)** while `performance` mode is active.

## Prerequisites

- Root (`sudo`) privileges
- Kernel support for `/sys/firmware/acpi/platform_profile` (e.g., `ideapad_laptop`) with `balanced` and `performance` profiles available:
  ```bash
  cat /sys/firmware/acpi/platform_profile_choices
  ```

## Setup

### 1. Create the script

```bash
sudo tee /usr/local/bin/ec-boost-reset.sh > /dev/null <<'EOF'
#!/bin/bash

PROFILE_FILE="/sys/firmware/acpi/platform_profile"
CYCLE_SECONDS=120
last_cycle=0

echo "ec-boost-reset started (cycle=${CYCLE_SECONDS}s)"

while true; do
    read -r profile < "$PROFILE_FILE" 2>/dev/null || profile="unknown"
    now=$EPOCHSECONDS

    if [ "$profile" = "performance" ]; then
        if (( last_cycle == 0 )); then
            last_cycle=$now
            echo "Detected performance mode; timer started"
        elif (( now - last_cycle >= CYCLE_SECONDS )); then
            echo "Cycling profile: balanced -> performance"
            printf 'balanced\n' > "$PROFILE_FILE"
            sleep 0.5
            printf 'performance\n' > "$PROFILE_FILE"
            last_cycle=$now
        fi
    else
        if (( last_cycle != 0 )); then
            echo "Left performance mode ($profile); timer reset"
        fi
        last_cycle=0
    fi

    sleep 20
done
EOF
sudo chmod +x /usr/local/bin/ec-boost-reset.sh
```

### 2. Create and enable the `systemd` service

```bash
sudo tee /etc/systemd/system/ec-boost-reset.service > /dev/null <<'EOF'
[Unit]
Description=Reset Lenovo EC boost timer in performance mode
After=multi-user.target tuned.service

[Service]
Type=simple
ExecStart=/usr/local/bin/ec-boost-reset.sh
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now ec-boost-reset.service
```

## Verification

```bash
systemctl status ec-boost-reset.service
```

Switch to `performance` mode and monitor package power/temps (`watch -n 1 sensors`) under a 6+ minute sustained load to confirm power does not drop at the 5-minute mark.

## Configuration

Edit `/usr/local/bin/ec-boost-reset.sh` and run `sudo systemctl restart ec-boost-reset.service` after making changes:

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `CYCLE_SECONDS` | `270` | Interval between profile cycles (seconds). |
| `sleep 0.3` | `0.3` | Time spent in `balanced` mode during reset. |
| `sleep 15` | `15` | Profile polling interval (seconds). |

## Uninstall

```bash
sudo systemctl disable --now ec-boost-reset.service
sudo rm -f /etc/systemd/system/ec-boost-reset.service /usr/local/bin/ec-boost-reset.sh
sudo systemctl daemon-reload
```
