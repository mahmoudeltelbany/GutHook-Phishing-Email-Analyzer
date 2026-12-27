# GutHook: Phishing Email Analyzer

**GutHook by HexRhino** examines suspicious emails, scores the risk and maps the attack to MITRE ATT&CK. It runs on Windows 10 and 11, Kali Linux, and Ubuntu 22.04 or newer.

**[Download GutHook and read the install steps](https://mahmoudeltelbany.github.io/hexrhino/#/product/guthook)**

![GutHook after analyzing a practice phishing email](screenshot.png)

## Project Status

**Status: Beta released, version 2.0.0rc2 (December 2026)**

## What GutHook Does

- **Email content analysis**: finds phishing language and social engineering, in English and Arabic.
- **URL analysis**: extracts links from the text, HTML, attachments and QR codes, and checks them for suspicious patterns without opening them.
- **Header analysis**: checks the sender identity and the SPF, DKIM and DMARC results.
- **Attachment analysis**: checks hashes, file types, archives and macros without running any file.
- **Risk score**: gives a score from 0 to 100, with the reason for every point.
- **MITRE ATT&CK and IOCs**: maps findings to attack techniques, and lists indicators of compromise.
- **Threat intelligence**: optional lookups in VirusTotal, AbuseIPDB, URLhaus and AlienVault OTX, with your own key.
- **Reports**: terminal, HTML, PDF and JSON.

## See for Yourself

- **Sample report** of a made-up phishing email: [PDF](examples/phishing_credential_report.pdf), [HTML](examples/phishing_credential_report.html) or [JSON](examples/phishing_credential_report.json)
- **[Detection accuracy](docs/accuracy.md)**: how it was measured, and what is missed
- **[Architecture](docs/architecture.md)**: how it is built, and why

![The dashboard of GutHook](docs/dashboard.png)

## Limits

GutHook is a beta and can miss phishing emails: in our tests it missed between three and six of every ten. It raised a false alarm on about 1 in 100 legitimate emails, most of them old. See [how this was measured](docs/accuracy.md). A low score does not mean that an email is safe. Use it to help you decide, not to decide for you.

## Technology

Python, PySide6 (desktop application), SQLAlchemy and ReportLab.

## License and source code

Copyright © 2026 Mahmoud Eltelbany (HexRhino). All rights reserved. This repository presents the product, and its source code is not published. You may use the beta free of charge, but you may not change, share or sell it. See the [software license](LICENSE.txt).
