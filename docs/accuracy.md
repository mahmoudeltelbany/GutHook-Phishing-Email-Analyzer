# How accurate GutHook is

Measured offline in December 2026. "Detected" means a score of at least 30 (Medium). I ran these measurements myself; nobody outside the project has repeated them.

## Phishing

| Collection | Messages | Detected | Score 60 or more |
| --- | --- | --- | --- |
| Nazario 2025 | 481 | **71.1%** (342) | 40.7% |
| Phishing Pot, 2022 to 2026 | 750 | **41.9%** (314) | 6.1% |

These messages were kept apart and not read while the rules were written.

## Legitimate mail

| Collection | Messages | False alarms |
| --- | --- | --- |
| SpamAssassin, about 2002 | 4,150 | **1.06%** (44) |
| Apache mailing lists, November 2026 | 2,735 | **0.11%** (3) |

About a third of the SpamAssassin messages were also used to tune the rules. On the 2,775 others, false alarms were 0.72% before the last extension of the phrase lists.

## Why the two phishing results differ

Phishing Pot is mail caught by honeypots. Much of it is advertising for casinos, prizes and pills, and GutHook is not a spam filter. Many messages are in German, Portuguese, Dutch or French, while the phrase rules know English and Arabic.

## How far to trust these numbers

- **The Nazario phishing was collected by one person at one domain.** Rules that compare a message with its recipient help there. With the recipient hidden, 44.3% (213) are detected.
- **The legitimate mail is old or technical.** There are no modern newsletters or invoices in it, so the rate of false alarms on business mail is unknown and may be higher.
- **Arabic was measured on translated text only**, not on real Arabic scams.
- **Real mailboxes contain far less phishing** than these collections.

## What is still missed

- Notices in languages other than English and Arabic
- Short messages with one link to a hacked site
- Text inside images
- Imitated companies that are not in the brand list
- Abuse of genuine services, such as Google Groups

A low score does not mean that an email is safe.

## Data

- [Nazario phishing corpus](https://monkey.org/~jose/phishing/), Jose Nazario, CC BY 4.0
- [Phishing Pot](https://github.com/rf-peixoto/phishing_pot), CC BY-NC 4.0
- [SpamAssassin public corpus](https://spamassassin.apache.org/old/publiccorpus/)
- [Apache mailing lists](https://lists.apache.org)

The messages are not part of this repository.
