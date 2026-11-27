---
title: "Brother MFC-1910W on FreeBSD"
date: 2026-11-23
tags: ["freebsd", "printing", "brother"]
draft: false
---

Problem: printer drivers are a problem, and this printer is no exception. Brother has no FreeBSD driver.

Fix: Brother's own FAQ says they do not support FreeBSD, but a generic Postscript/PCL driver works for Postscript or PCL compatible products. For Laser products, use the Ghostscript `hl1250` or `hl7x0` driver.

Reference: https://support.brother.com/g/b/faqend.aspx?c=za&lang=en&prod=mfc1910w_eu_as&ftype3=100257&faqid=faq00100602_000

Environment: FreeBSD, Brother MFC-1910W, noted 2021. "Play around with the following info" was the honest state of the note then and probably still is.
