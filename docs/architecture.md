# How GutHook is built

GutHook reads an email as data. It never opens a link and never runs or opens an attachment.

```mermaid
flowchart LR
    M[".eml, .msg, text or URL"] --> P[Parser]
    P --> C[Content]
    P --> U[URLs]
    P --> H[Headers]
    P --> A[Attachments]
    C & U & H & A --> K[Correlation]
    K --> S[Score, 0 to 100]
    S --> T[MITRE ATT&CK and IOCs]
    T --> R[Terminal, HTML, PDF, JSON]
    T --> D[(Local history)]
    I[Threat intelligence, optional] -.->|shown, never scored| R
```

The desktop application and the command line use the same services. Each analysis area is a separate module with the same interface, and a test checks that the layers only depend downwards.

## Scoring

Severity and confidence are separate. Severity says how bad the result would be, and confidence says how strongly the evidence points to it.

An `.exe` hidden in an archive has critical severity and high confidence. A failed SPF check has medium severity but low confidence, because ordinary forwarding also breaks SPF.

| Score | Level |
| --- | --- |
| 0 | Informational |
| 1 to 29 | Low |
| 30 to 59 | Medium |
| 60 to 79 | High |
| 80 to 100 | Critical |

The score ranks messages for review. It is not a probability.

## Design decisions

| Decision | Reason |
| --- | --- |
| **Offline by default** | An analysis must not tell the attacker that somebody is looking. Live SPF, DKIM and DMARC checks and lookups run only on request. |
| **A lookup is a plan that you approve** | You see the exact values and services first, and nothing else is sent. |
| **Outside answers never change the score** | The same message would otherwise score differently from day to day, and the measured accuracy would no longer hold. |
| **A check that could not be made scores zero** | It is listed separately, never guessed. |
| **Reports are inert** | The HTML report has no scripts, images or links, and a Content-Security-Policy blocks anything else. Addresses in the IOC list are defanged. |
| **Archives are limited** | 50 MB per message, 3 nested levels and 1,000 files per archive, against decompression bombs. |
| **Folders are analyzed in separate processes** | One bad file gives an error entry and does not stop the others. |

## Technology

Python, PySide6, SQLAlchemy with SQLite, Typer, Rich and ReportLab. About 390 automated tests, and a benchmark that fails when detection gets worse.

See also the [detection accuracy](accuracy.md) and a [sample report](../examples/phishing_credential_report.pdf).
