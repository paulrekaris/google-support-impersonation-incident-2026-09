# Incident record: Google Support impersonation

Part of [Google Support impersonation: a social engineering incident record](README.md).

Author: Paul Rekaris, independent researcher, Melbourne, Australia    
Last updated: 22 December 2026

Terms are defined in the [definitions](standards-mapping.md#definitions).

This record is general information. See the [disclaimer](README.md#disclaimer).

## Timeline

All times are Melbourne time (AEST on this date) and approximate unless stated.

| Date and time | Event |
|---|---|
| 12 Sep 2026, 12:49 pm | Unsolicited international call showing +1 646 807 XXXX (masked), a New York City number that may have been spoofed. Caller gives a name, says he is from Google Support, cites a data breach at a financial services company whose newsletter I subscribe to. |
| During the call | Caller gives +1 650 253 0000, Google's published corporate number, apparently to establish credibility. He tells me to expect an email from Google. |
| 12:50 pm | Genuine Google "Verify recovery email" message arrives. An unknown Gmail account wants my address as its recovery email. The caller did not ask for the code. |
| Later in the call | The caller tells me to type a Google Sites address into my browser and describes the page as a portal for the matter. The page closely resembles a Google sign-in screen. I enter my email address only. The caller presses me to act quickly and wants me to log in and tell him what I see. I ask him to explain why, and his answer does not add up. The page then asks for my password. I become suspicious, place the caller on hold and inspect the link. He sounds impatient, asks what is wrong and appears to be rushing me. I tell him I am not comfortable entering my password and say I am going to hang up. |
| Shortly after | Call ended. My address removed from the unknown account using Google's "Remove email" function. Google security activity, devices, third-party connections and browser reviewed. No unauthorised access found. Computer scanned for malware and cookies. Downloads, installed apps and files checked for unexpected activity and unfamiliar programs. The Sites link checked on VirusTotal, which did not flag it as unsafe. Gmail security settings strengthened and password changed. The scan and the file, download and app checks found nothing unexpected. Browser history for the link deleted. |
| By 12 Sep | Sites page reported to Google. Incident reported to Scamwatch. Report sent to the company's security address. Call details, the Google email and screenshots retained. |
| 13 Sep | FTC acknowledges my report. |
| By 27 Sep | Report also lodged with the FBI's Internet Crime Complaint Center. Report forwarded to a named person at the company. |
| 7 Oct, 5:51 am | A second Google "Verify recovery email" message arrives, from a different Gmail account I do not know. No one called me about it. I cannot say whether it is connected to the September call. |
| 5 Dec | Third report to the company, a follow-up quoting the first and attaching the FTC acknowledgement. The company replies the same day, thanks me for reporting it to the authorities, and says it will make sure its security team sees the report so they can track these patterns. |

Note on sequence: this timeline follows my recollection when I reviewed the record in December 2026. My reports in September 2026 describe the Sites page before the Google email and do not mention the password request, the pressure to act quickly or my questions to the caller.

## The Google email

The message was a genuine Google notice titled "Verify recovery email". It said an unfamiliar Gmail account wanted to use my address as its recovery email, gave a code valid for 24 hours, and offered a link to remove my address from that account. I did not use or share the code. I used the removal link. The full headers are retained.

This email is how the caller earned my trust. He told me to expect it, and it arrived within about a minute, in my own inbox, from Google's real system. Everything else he said I could have doubted. This one I could check, and it was real.

The caller had almost certainly triggered it. The email exists because someone entered my address as the recovery email for an account that, in all likelihood, he or his associates control. The email was real, but that says nothing about who caused it to be sent.

## Warning signs

Looking back, these should have set off alarm bells sooner:

- **Urgency.** He created a sense of urgency. In hindsight there was no sensible reason for it. He sounded impatient when I placed him on hold to inspect the link.
- **A realistic sign-in page.** The page closely resembled a Google sign-in screen. Appearance does not prove that a page is genuine. The Swiss National Cyber Security Centre advises that genuine Google sign-in pages are only at accounts.google.com.
- **An unclear reason to log in.** He wanted me to log in and tell him what I saw. Google would not need me to do that.
- **An explanation that did not add up.** I asked him to explain, and something about his reasoning was off.
- **A request for my password.** This is where I stopped.
- **The call itself.** [Google says it will never call you about your account security or ask for your password by phone](https://support.google.com/faqs/answer/17170932).

## What I did

1. Placed the caller on hold and inspected the link. Declined to enter my password, told the caller I was not comfortable doing that, and ended the call.
2. Removed my address from the unknown account.
3. Reviewed account security activity, signed-in devices, third-party connections and the browser.
4. Immediately afterwards, searched my computer for malware and cookies, and checked my downloads, installed apps and files for unexpected activity and unfamiliar programs.
5. Checked the Sites link on VirusTotal on 12 September 2026. It did not flag the link as unsafe. That is not proof the page was safe, and I treated it as hostile regardless.
6. Strengthened my Gmail security settings and changed my password.
7. Found nothing unexpected in the scan or in the file, download and app checks. Afterwards deleted my browser history for the link. I recorded the link before deleting the history entry. The deletion was a deliberate privacy measure, and the visit is documented in the retained screenshots and reports.
8. Preserved evidence: call details, the Google message, screenshots.
9. Reported to the platform being abused (Google), the company named by the caller, and three public bodies (Scamwatch, the FTC and IC3).

## Assessment

**In incident terms.** This was an attempted account compromise, stopped before the caller gained access. I found no evidence of unauthorised access, so I treat it as an incident and not a data breach. I rate the likelihood of it succeeding as possible, because the caller was convincing and I had already entered my email address. I rate the consequence as high, because access to an email account can be used to reset the passwords on other accounts. After the steps I took, I rate the residual risk as low to moderate.

**Established.** The call was unsolicited. The recovery-email message was genuine Google mail. It arrived within a minute of the caller predicting it. No credential or code left my control. The Sites page no longer loads. Whether Google removed it, the operator took it down, or something else happened is not known.

**Inferred, not tested.** The prediction of a real Google email was probably meant to make the caller look like Google, and it did build my trust in him. A correct prediction shows that the caller controlled the trigger. It does not show that he worked for Google. By my recollection the email arrived before I entered my address on the Sites page, which suggests the caller already had my address. I have no way to confirm that.

**Similar cases.** [Switzerland's National Cyber Security Centre described a similar scam](https://www.bacs.admin.ch/en/26w38-en) on 22 September 2026, ten days after my call. The attacker entered the victim's address as the recovery address for a Google account, which caused Google to send a genuine email. A caller claiming to be from Google Support then directed the victim to a login form on Google Sites. The similarities suggest a known method. They do not show that the same people were involved.

**Unknown.** What the caller would have done next, had I entered my password. He may have tried to sign in at once, change the password and lock me out of my account. Whether the company has had similar reports. Why the Sites page went dead.

## Indicators

Published so others can recognise the pattern. The call was international and carried a New York City area code. Caller ID can be spoofed and VoIP numbers are not tied to a place, so the prefix does not establish where the caller was.

- Calling number: +1 646 807 XXXX (New York City area code, international call to Melbourne, 12 September 2026). The last four digits are masked because callers often spoof numbers, which can belong to unrelated people, and numbers are reassigned. The full number is held in my private evidence.
- Name used: the caller gave a name. It is not published here, because it is likely an alias and could belong to an unrelated person. It is recorded in my private evidence.
- Number quoted for credibility: +1 650 253 0000 (Google's real switchboard, not a support line)
- Page: hxxps://sites[.]google[.]com/view/recovery-cases-review (dead link: no longer loads as of 21 December 2026; left defanged because a dead address can be registered again by someone else)
- Pretext: a data breach at a service the target subscribes to
- Pressure: a sense of urgency, with no clear reason given for logging in
- Password request: I was asked to enter my password after entering my email address on the Sites page
- Trigger: a real "Verify recovery email" message from Google, from an unrelated Gmail account (address withheld, held in evidence)

## Risks

Risk ratings follow the qualitative approach of ISO 31000 and ISO/IEC 27005 (see the [references](standards-mapping.md#references)). They are my judgement.

| Risk | Likelihood | Consequence | Treatment |
|---|---|---|---|
| This attempt succeeds: the caller gets my password and a code, and takes over my email account | Possible | High | Do not enter a password or share a code during a call. Use a passkey or multi-factor authentication. |
| Further contact using the same or a new pretext | Possible | Moderate | Treat every inbound call claiming to be a platform as untrusted. End it and contact the organisation through a number you find yourself. |
| My address already sits on target lists (the company told me of a leak in 2022, and a second unexpected recovery email arrived in October 2026) | Likely | Low to moderate | Expect more phishing. Do not reply to or click anything unsolicited. |
| A follow-up call impersonating police or ReportCyber and citing a fake cybercrime report built from breached data. Scamwatch warned of this pattern in December 2025 | Possible | High if acted on | Never read out a one-time PIN. Hang up and use contact details from the organisation's official site. |
| A later attempt to take over the account through the recovery channel | Unlikely | High | Keep recovery details current. Use strong two-step verification. Review recovery settings after any unexpected Google message. |
| The company named by the caller is not told, or does not act | Possible | Moderate | Report to that company directly and keep a copy. Do not rely on one channel. |
| Over-reading one incident | Possible | Low | Describe it as a case study. Do not draw wider conclusions from one case. |

## Lessons learnt

- A correct prediction of a real email is not evidence of who is calling. The caller can trigger the email himself.
- Entering even an email address on a page reached by phone tells the scammer that you are real and paying attention.
- Scammers mention a service you really use to make the story believable. That does not mean there was a breach.
- Google says it will never call you about your account security. A Google Sites page can be made by anyone and carries no authority from Google.
- If a caller's reasons do not make sense, trust that feeling. If you are not sure, stay calm and polite, and hang up. You do not need to work out what is wrong first.
- Never enter a password because a caller asked you to.
- Hang up before you verify a request. A genuine organisation will let you call back.
- Use the platform's own removal function the moment an unknown account claims your address. It worked here.
- Report to the platform, the company named by the caller and the authorities. The thread I hold records no reply from the company's security address. A reply came on 5 December, to my third report.
- Leaked contact data stays useful to scammers for years. The company told me in 2022 that my email address had leaked, and the call came in September 2026.
- Keep dated evidence. It makes later reports easier to write and to check.
