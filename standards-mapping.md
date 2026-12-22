# Standards mapping, definitions and references

Part of [Google Support impersonation: a social engineering incident record](README.md).

Author: Paul Rekaris, independent researcher, Melbourne, Australia  
Last updated: 22 December 2026  

This file maps the incident in [incident-record.md](incident-record.md) against published frameworks, and gives the definitions and sources used across all four files.

This record is general information. See the [disclaimer](README.md#disclaimer).

## Mapping to ISO references

Stage names are shortened. They follow the wording OVIC uses in Standard 6, which covers the same stages.

| Stage (ISO/IEC 27035-1:2023) | What happened | ISO/IEC 27001:2022 Annex A |
|---|---|---|
| Prepare | Not documented in this record. | 6.3 Awareness, education and training; 5.7 Threat intelligence |
| Detect and report | Recognised the call as hostile. Reported to Google, the company named by the caller, Scamwatch, FTC, IC3. | 6.8 Information security event reporting; 5.5 Contact with authorities |
| Assess and decide | Judged it a scam. Established that only an email address had been entered. | 5.25 Assessment and decision on information security events |
| Respond | Ended the call. Removed the address from the unknown account. Reviewed account activity. Scanned the computer and checked downloads, apps and files for unfamiliar programs. Checked the link on VirusTotal. Strengthened Gmail settings and changed the password. | 5.26 Response to information security incidents; 8.5 Secure authentication |
| Learn lessons | This record. | 5.27 Learning from information security incidents; 5.28 Collection of evidence |

## Mapping to Victorian and Australian Government frameworks

These frameworks bind organisations. This incident involved a personal Gmail account and no public sector information, so nothing in it was notifiable to OVIC, ASD or the Department of Home Affairs. As with the ISO standards, I use them to help structure the review and do not claim to conform to them. Requirements are paraphrased.

### OVIC: Victorian Protective Data Security Standards 2.0

Standard 6, Information Security Incident Management, sets five phases (element E6.030). They match the ISO/IEC 27035-1 stages above.

| E6.030 phase | This incident |
|---|---|
| Plan and prepare | Not documented in this record. |
| Detect and report | Recognised the call as hostile. Reported to Google, the company named by the caller, Scamwatch, the FTC and IC3. |
| Assess and decide | Judged it a scam. Established that only an email address had been entered. |
| Respond: contain, eradicate, recover, notify | Ended the call. Removed my address from the unknown account. Scanned the computer. Changed the password. Notified the platform and the company named by the caller. |
| Lessons learnt | This record. |

Other elements:

- **E6.040 (register):** this record serves as my register entry.
- **E6.050 (administrative or criminal):** this was an attempted fraud, so I referred it outside, to Scamwatch, the FTC and IC3.
- **E6.010, E6.020, E6.060 (documented plans, roles, annual testing):** not applicable to an individual.
- **E5.020 to E5.040 (awareness training):** not documented in this record.
- **Standard 9, Information Security Reporting to OVIC (E9.010):** OVIC's Incident Notification Scheme, version 4.0 of March 2026, applies to Victorian public sector bodies and sets notification for incidents affecting information at business impact level 2 or higher, as soon as practical and within 30 days of identification. Not triggered here.

### ASD: Information Security Manual, Guidelines for cyber security incidents (December 2026)

| Control | Requirement | This incident |
|---|---|---|
| ISM-0576, ISM-1784 | An incident management policy and response plan, tested at least annually. | Not applicable to an individual. |
| ISM-0125, ISM-1803 | An incident register recording when the incident occurred and was discovered, what happened, the response actions and who it was reported to. | This record holds those fields. |
| ISM-0123 | Report incidents to the chief information security officer. | Not applicable to an individual. |
| ISM-0140 | Report incidents to ASD as soon as possible. | Not done through ReportCyber. I reported to Scamwatch, which ASD's guidance names for scams. |
| ISM-0917 | On finding malicious code, isolate, scan and clean or rebuild. | Not triggered. The scan found nothing. |
| ISM-0138 | Keep evidence integrity: log actions, keep chain of custody. | Partly met. I kept screenshots, the Google message headers and my reports. I recorded the link before deleting browser history for it, as a privacy measure, so the visit rests on those. |
| ISM-1213 | After remediation, keep enhanced monitoring until there is evidence the threat has gone. | Not documented in this record. |

### ASD guidance for individuals: Recover from scams

ASD's ACSC guidance for a scam where no money was lost and no details were given sets out steps. This incident against them:

- **Stop contact and record what happened:** done, and this record.
- **Report to Scamwatch and the platform:** done.
- **Uninstall software added through the scammer's links and scan for malware:** nothing was installed. The scan found nothing.
- **Review account activity and login history:** done.
- **Change passwords, use passkeys, unique passwords and multi-factor authentication:** the password was changed and Gmail security strengthened. The specific measures are not recorded here.
- **Report to ReportCyber, which ASD's guidance directs to cases where money was lost, personal information was stolen, or someone has access to a device, network or account without consent:** not filed. I lost no money, entered an email address only and found no unauthorised access.
- **IDCARE, which ASD's guidance names for data breaches:** not contacted.

### Australian Government entities: PSPF

The Protective Security Policy Framework (Release 2025) binds Australian Government entities, who must report significant security incidents to the relevant authority, including the Department of Home Affairs. Not applicable. I have cited the framework and not its policy numbers, which I have not checked against the 2025 release.

## Definitions

Where a term comes from a standard or an agency, the source is named and is listed in the references. Definitions are paraphrased.

| Term | Meaning |
|---|---|
| Attack surface | All the points where an attacker could try to get in. For a person, these include phone numbers, email accounts, recovery details and connected apps. |
| Caller ID spoofing | Falsifying the number or name a call displays, so the call appears to come from another number or place. |
| Case study | A detailed account of one incident. It illustrates a method and does not establish how common it is. |
| Defanging | Altering a web address or email address so it cannot be clicked or opened by accident, for example writing hxxps and putting the dots in brackets. |
| Indicator | An observable trace of an attack, such as a phone number, web address or account name, recorded so that others can recognise the pattern. |
| Information security event | An identified occurrence that indicates a possible breach of security policy or a failure of controls, or a previously unknown situation that may matter to security (ISO/IEC 27000). |
| Information security incident | One or more related, identified security events that can harm an organisation, its assets or individuals, or compromise its operations (OVIC Incident Notification Scheme, version 4.0). |
| Limited use obligation | ASD's commitment that information voluntarily given to it about cyber security incidents cannot be used for regulatory purposes (Information Security Manual). |
| Malware | Software designed to harm a device or steal information, such as viruses, ransomware and spyware. |
| Multi-factor authentication | Sign-in that needs more than a password, such as a code from an authenticator app or a security key. Google calls its version 2-Step Verification. |
| One-time PIN | A short-lived code sent to an email address or phone to prove control of it. It should never be read out to a caller. |
| Passkey | A sign-in credential stored on a device and unlocked with a fingerprint, face or screen lock. It replaces a password and cannot be handed to a fake page. |
| Phishing | Fraudulent contact, by email, message, call or fake page, designed to obtain credentials, codes, money or personal information. |
| Pretext | The invented story that justifies the contact. Here it was a data breach at a service I subscribe to. |
| Recovery email | A second address an account uses to verify identity or regain access. Here the caller's account asked to use my address as its recovery email. |
| ReportCyber | Australia's national cybercrime reporting tool, run jointly with police. Reports are sent to police for review. |
| Residual risk | The risk that remains after treatment (ISO 31000, ISO/IEC 27005). |
| Scamwatch | The National Anti-Scam Centre's service for reporting scams in Australia. |
| Social engineering | Manipulating a person into an action or a disclosure, as opposed to breaking into a system by technical means. Here the recovery-email step made the caller look like Google. |
| Vishing | Phishing by voice call. |
| VoIP | Voice over internet protocol: a call carried over the internet. A VoIP number is not tied to a physical place. |

## References

- ISO/IEC 27001:2022, Information security, cybersecurity and privacy protection, Information security management systems, Requirements, Annex A controls 5.5, 5.7, 5.25 to 5.28, 6.3, 6.8, 8.5: https://www.iso.org/standard/27001
- ISO/IEC 27035-1:2023, Information security incident management, Part 1: Principles and process: https://www.iso.org/standard/78973.html
- ISO/IEC 27000, Information security management systems, Overview and vocabulary (source of the event definition; the 2018 edition is at https://www.iso.org/standard/73906.html and ISO lists a 2026 replacement)
- ISO 31000:2018, Risk management, Guidelines: https://www.iso.org/standard/65694.html
- ISO/IEC 27005:2022, Information security, cybersecurity and privacy protection, Guidance on managing information security risks: https://www.iso.org/standard/80585.html
- National Institute of Standards and Technology, SP 800-61 Revision 3, Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile, April 2025: https://csrc.nist.gov/pubs/sp/800/61/r3/final
- National Institute of Standards and Technology, SP 800-53 Revision 5, Security and Privacy Controls for Information Systems and Organizations, controls SA-15(5) and SC-7(5): https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
- Australian Signals Directorate, Australian Cyber Security Centre, Help during a cybercrime: https://www.cyber.gov.au/guidance/help-during-a-cybercrime
- Office of the Victorian Information Commissioner, Victorian Protective Data Security Standards 2.0, Implementation Guidance V2.4, January 2026: https://ovic.vic.gov.au/wp-content/uploads/2026/01/VPDSS-2.0-Implementation-Guidance-V2.4.pdf
- Office of the Victorian Information Commissioner, Information Security Incident Notification Scheme, version 4.0, March 2026: https://ovic.vic.gov.au/wp-content/uploads/2026/07/2026-OVIC-Information-Security-Incident-Notification-Scheme-V4.0.pdf
- Australian Signals Directorate, Information Security Manual, Guidelines for cyber security incidents, December 2026: https://www.cyber.gov.au/ism/2026-12/guidelines-for-cyber-security-incidents
- Australian Signals Directorate, Australian Cyber Security Centre, Recover from scams: https://www.cyber.gov.au/recover-from-scams
- National Anti-Scam Centre, Scamwatch, "Scam alert: police and digital currency exchange impersonation scam", 10 December 2025: https://www.scamwatch.gov.au/about-us/news-and-alerts/scam-alert-police-and-digital-currency-exchange-impersonation-scam
- Department of Home Affairs, Protective Security Policy Framework, Release 2025: https://www.protectivesecurity.gov.au/pspf-annual-release
- VirusTotal, "How it works": https://docs.virustotal.com/docs/how-it-works
- National Anti-Scam Centre, Scamwatch, "Phone scams": https://www.scamwatch.gov.au/types-of-scams/phone-scams
- Australian Communications and Media Authority, "Phone and SMS scams": https://www.acma.gov.au/phone-and-sms-scams
- National Cyber Security Centre (UK), "Phishing scams: If you've shared sensitive information", version 2.0, reviewed 5 September 2022: https://www.ncsc.gov.uk/collection/phishing-scams/what-to-do
- National Anti-Scam Centre, Scamwatch, "What to do if you've been scammed": https://www.scamwatch.gov.au/stop-check-protect/what-to-do-if-youve-been-scammed
- IDCARE, "What is a remote access scam?", fact sheet: https://www.idcare.org/fact-sheets/remote-access-scam
- Google, "Google Account Security Scam via Phone Call": https://support.google.com/faqs/answer/17170932
- Google, "Sign in with app passwords": https://support.google.com/accounts/answer/185833
- National Cyber Security Centre (Switzerland), "Week 38: Genuine Google emails, fake support and a dangerous back door", 22 September 2026: https://www.bacs.admin.ch/en/26w38-en
- US Federal Trade Commission, "How To Recognize and Avoid Phishing Scams": https://consumer.ftc.gov/articles/how-recognize-avoid-phishing-scams
- Troy Hunt, "A Sneaky Phish Just Grabbed my Mailchimp Mailing List", 25 March 2025: https://www.troyhunt.com/a-sneaky-phish-just-grabbed-my-mailchimp-mailing-list/

The standards are copyright ISO and are cited by clause only.
