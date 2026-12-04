---
title: "Set ThinkPad charge thresholds"
date: 2026-12-04T20:38:55+02:00
draft: false
tags: ["hardware"]
---

On battery-heavy laptops the killer is not cycles, it is sitting pinned at 100% and warm. Cap the charge range and the cells live longer. Stock Fedora picked this up out of the box on my ThinkPad T490 (Fedora 45, kernel 7.3.6).

Environment: Fedora 45, ThinkPad T490.

Check the current thresholds:

```bash
cat /sys/class/power_supply/BAT0/charge_control_start_threshold
cat /sys/class/power_supply/BAT0/charge_control_end_threshold
```

Mine came preconfigured as 75 (start) and 80 (stop). If you want different values:

```bash
echo 75 | sudo tee /sys/class/power_supply/BAT0/charge_control_start_threshold
echo 80 | sudo tee /sys/class/power_supply/BAT0/charge_control_end_threshold
```

Setting the end threshold below the current charge takes effect immediately, the battery simply stops filling.

The values persist across reboots on their own, no service or cron job needed.

The gotcha: 80% of my 47.5 Wh battery is 38.0 Wh, so every normal charge gives about 20% less runtime. Most weeks that is a fair trade. Before a long unplugged day, temporarily raise the ceiling:

```bash
echo 100 | sudo tee /sys/class/power_supply/BAT0/charge_control_end_threshold
```

Charge, travel, then set it back to 80 afterwards. The battery ages quietly and thanks you.
