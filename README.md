# Phishing Email Analysis (LetsDefend lab)

## Summary
An email dated 8 February 2021 posed as business correspondence from `united.com.sg` and used a payment lure to get the reader to open an attachment. The attachment contained a Windows executable flagged by 59 of 70 vendors on VirusTotal.

**Verdict:** Malicious phishing email | **Severity:** High | **Action:** Escalate

## Email details
| Field | Value |
|---|---|
| From / Return-Path | `yanting@united[.]com[.]sg` |
| To | `admin@malware-traffic-analysis[.]net` |
| Subject | united scientific equipment |
| Date | 8 Feb 2021, 07:15 UTC |
| Originating IP | `71.19.248.52` |

## Attachment
- File: `united scientific equipent.exe`
- SHA256: `9909753bfb0ac8ab165bab3555233d03b01a9274a92e57c022f87ccbe51ca415`
- VirusTotal: 59/70, popular label `trojan.msil/loki`

## Why it is malicious
- Executable file sent with a business email.
- Payment lure ("Swift Payment Copy, incorrect bank details") that doesn't fit the subject.
- Sending server shows as `unknown` in the Received header, a possible sign of spoofing.
- High VirusTotal detection count.

## Recommended actions
1. Quarantine the email and search other mailboxes for it.
2. Block the file hash, and block the sending IP after checking it.
3. Check whether anyone opened the attachment.
4. If it ran, isolate the host and reset the user's passwords from a clean device.

## Limitations
- No SPF, DKIM or DMARC results were visible in the headers reviewed, so spoofing is not confirmed.
- I did not run the file. Vendors disagree on the family (Loki, Agent Tesla), so I treat it as a trojan, likely an information stealer.
