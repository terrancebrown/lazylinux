---
title: "Fix flaky suspend resume on Fedora"
date: 2026-11-23
tags: ["fedora", "suspend", "hardware"]
draft: false
---

Problem: resuming from suspend was finicky. My working theory was the LTE modem, because the failures smelled like a device not waking cleanly.

Fix: disable the modem in the BIOS. Initial testing looked good: resume from suspend worked perfectly afterwards.

Environment: ThinkPad T440p with built-in LTE, Fedora, noted 2021. Your mileage will vary; this is a diagnosis record, not a universal cure.
