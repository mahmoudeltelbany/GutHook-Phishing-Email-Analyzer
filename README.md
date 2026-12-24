# Phishing Analyzer Engine

This project is now **GutHook**, a phishing email analyzer for Windows, Kali Linux and Ubuntu. The beta is ready to download.

**[Download GutHook and read the install steps](https://mahmoudeltelbany.github.io/hexrhino/#/product/guthook)**

## Project Status

**Status: Beta released, version 2.0.0rc2 (December 2026)**

This repository holds the description of the project. The source code of GutHook is not published here.

## What GutHook Does

- **Email content analysis**: finds phishing language and social engineering, in English and Arabic.
- **URL analysis**: extracts links from the text, HTML, attachments and QR codes, and checks them for suspicious patterns without opening them.
- **Header analysis**: checks the sender identity and the SPF, DKIM and DMARC results.
- **Attachment analysis**: checks hashes, file types, archives and macros without running any file.
- **Risk score**: gives a score from 0 to 100, with the reason for every point.
- **MITRE ATT&CK and IOCs**: maps findings to attack techniques, and lists indicators of compromise.
- **Threat intelligence**: optional lookups in VirusTotal, AbuseIPDB, URLhaus and AlienVault OTX, with your own key.
- **Reports**: terminal, HTML, PDF and JSON.

## Limits

GutHook is a beta and can miss phishing emails: in our tests it missed between three and six of every ten. A low score does not mean that an email is safe. Use it to help you decide, not to decide for you.

## Technology

Python, PySide6 (desktop application), SQLAlchemy and ReportLab.

## License

GutHook has its own [software license](https://mahmoudeltelbany.github.io/hexrhino/#/license). The LICENSE file in this repository covers only the content of this repository, not GutHook.
