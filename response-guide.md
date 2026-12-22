# Response guide: what to do if you receive a Google Support impersonation call

Part of [Google Support impersonation: a social engineering incident record](README.md).

Author: Paul Rekaris, independent researcher, Melbourne, Australia    
Last updated: 22 December 2026

Sources for the standards named here are in the [references](standards-mapping.md#references). Terms are defined in the [definitions](standards-mapping.md#definitions).

## If this happens to you

This is a general guide only. Every incident is different, and not every step will apply to you. Consider your own circumstances, use your judgement, and get professional advice if you need it. See also the [disclaimer](README.md#disclaimer).

If you hung up and gave nothing away, you may only need the critical steps, a quick check of your account and a report to Scamwatch. The later steps are for people who clicked a link, gave details or sent money, or who want to be thorough.

For a one-page version to print, see the [scam call checklist](scam-call-checklist.pdf).

If you are reading this late, start at the first step and work through those that apply to you.

Steps are grouped by urgency. The sources behind them are under [How the steps were chosen](#how-the-steps-were-chosen).

### Critical: do now

ASD: Act now. ISO/IEC 27035-1: respond, contain.

1. If you are not sure about a call, hang up. Stay calm and polite. You do not owe the caller an explanation. Do not respond to threats, and do not call the number back.
2. Do not click links. Do not give anyone remote access to your computer or accounts.
3. Do not enter a password, read out any code or approve any sign-in prompt because a caller asks you to. A verification email that arrives while the caller is on the line was set off by the caller or an associate (from this incident).
4. If you have already clicked a link, close the page and enter nothing more.
5. If you let the caller connect to your computer or phone, disconnect that device from the internet now. Turn off Wi-Fi and mobile data, unplug the network cable, or switch on aeroplane mode. Then use a different device you trust to change your banking, email and social media passwords, and contact your bank as in step 7. This follows [IDCARE's advice on remote access scams](https://www.idcare.org/fact-sheets/remote-access-scam).
6. If you gave a password or code, change the password now from a device you trust. If you are locked out of your Google Account, start recovery at once at [g.co/recover](https://g.co/recover).
7. If you sent money or gave bank or card details, contact your bank now using the number on its official website.

[Google says it will never call you about your account security](https://support.google.com/faqs/answer/17170932). Other organisations, such as your bank, may call you. If one does, hang up and call back on the number on its official website.

### Urgent: do within the hour

These can wait until the critical steps are done.

ASD: Act now. ISO/IEC 27035-1: respond, contain.

1. Capture evidence: screenshots, the calling number, times, and the full headers of any email. Pages like the one used here can disappear (from this incident).
2. If an unknown account has claimed your address, use the platform's own removal option (from this incident).
3. Review account activity, signed-in devices, third-party connections, forwarding rules, delegated access and recovery details. Remove anything you do not recognise.
4. If you gave your password or a code, sign out of all active sessions. Then open [your Google app passwords](https://myaccount.google.com/apppasswords) and delete every entry. If the page is unavailable or empty, there may be nothing to delete. This follows [advice from Switzerland's National Cyber Security Centre](https://www.bacs.admin.ch/en/26w38-en).
5. If you clicked a link, update your security software and start a full scan. ASD, the UK's NCSC and the US FTC all advise a scan if you may have opened something harmful.

### Important: do the same day

ASD: Act now and the start of Recover. ISO/IEC 27035-1: respond, eradicate and notify.

1. Scan your computer for malware, if you have not already. Check downloads, installed apps and files for anything unfamiliar. Remove any software the scammer's links installed or the caller had you install. If the caller connected to your device, do this before you use it again, and ask a qualified technician if you are unsure.
2. Change passwords on key accounts. Use passkeys where available, unique passwords and multi-factor authentication. If someone got into your Google Account, change any passwords saved in it, starting with your bank and email.
3. Report the scam to the platform and to Scamwatch. Report through ReportCyber if you lost money, your personal information was stolen, or someone has access to your device, network or account without your consent. Contact IDCARE if your personal information is at risk. Links are under [Where to report](#where-to-report).
4. Write down what happened while it is fresh, and update it as outcomes arrive (from this incident).
5. Expect follow-up contact, including offers to recover lost money and calls that impersonate police or ReportCyber. Never read out a one-time PIN. Hang up and use contact details from the organisation's official website.

### Less urgent: do within a week

ASD: Act now and the start of Recover. ISO/IEC 27035-1: notify.

1. Report the scam to the business the caller claimed had been breached. Use the security or support contact on that business's official website, not one the caller gave you.
2. Contact your state or territory fair trading agency if the caller impersonates an Australian business.
3. Check any link on a scanner such as VirusTotal. A clean result is not proof that the page is safe (from this incident). VirusTotal shares what you submit, so do not submit a link that contains your personal details.

### Can wait: do within 30 days

Do these as soon as practically possible. I recommend finishing them within 30 days.

ASD: Recover and Protect yourself. ISO/IEC 27035-1: lessons learnt. NIST: recover.

1. Work out how your details were found. Check breach notices from services you use and compare their dates with when you joined (from this incident).
2. Review your recovery details and account security, then check them again from time to time.

Treat unsolicited contact that refers to this record, or offers help with an incident like it, as possible fraud. Do not give information, evidence or account details in reply.

## Handling calls from unknown numbers

1. Where practical, do not answer calls from numbers you do not recognise. Let them go to voicemail. [Scamwatch](https://www.scamwatch.gov.au/types-of-scams/phone-scams) and [ACMA](https://www.acma.gov.au/phone-and-sms-scams) both advise this. A real caller can leave a message.
2. If you answer, do not give your name or confirm any details. Ask who is calling, which organisation they are from and what it is about (my suggestion).
3. Do not rely on the answers. A scammer can give a false name and may already know your name or address. The number on your screen can be faked.
4. To check, hang up and call the organisation on a number you find yourself, such as on its official website. Do not use contact details the caller gives you.
5. Do not rely on blocking numbers. Scammers can fake or change them. It works better to reduce the ways in: silence unknown callers on your phone, use a passkey or multi-factor authentication, and remove old recovery details, devices and app access you no longer need.

Step 5 borrows two ideas from [NIST SP 800-53 Revision 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final). They are "attack surface reduction" (SA-15(5)), which means giving attackers fewer ways in, and "deny by default, allow by exception" (SC-7(5)), which means letting in only what you have approved. NIST wrote them for organisations' systems and networks, and I have applied the ideas to a personal phone and account.

## How the steps were chosen

I have found no standard that prescribes these labels or fixed time bands. The time bands, including the 30 days, are my choice. They follow the principle in NIST SP 800-61 Revision 3 that the speed of response should depend on scope and likely impact. ASD advises stopping contact with a scammer immediately. ASD and Scamwatch both advise contacting your bank immediately if you have lost money. The grouping follows three published models:

- **ASD, "Help during a cybercrime":** each scenario is split into Warning signs, Act now, Recover and Protect yourself. Critical and Urgent match Act now. Important and Less urgent match Act now and the start of Recover. Can wait matches the rest of Recover and Protect yourself.
- **ISO/IEC 27035-1:2023 and OVIC Standard 6 (E6.030):** respond (contain, eradicate, recover, notify), then lessons learnt.
- **NIST SP 800-61 Revision 3 (April 2025):** detect, respond and recover, supported by govern, identify and protect.

Adapting the steps to your situation is consistent with published guidance. NIST SP 800-61 Revision 3 recognises that detailed procedures cannot cover every possible situation (section 2.3). ISO 31000:2018 includes a customised approach among its risk management principles.

Steps marked "from this incident" are not on ASD's list. I added them from what happened to me.

## Reporting channels used

- Google: the Sites page and associated activity
- Scamwatch (Australia)
- US Federal Trade Commission
- FBI Internet Crime Complaint Center (IC3)
- The security contact of the company the caller said had been breached

## Where to report

Links checked on 21 December 2026.

- Scamwatch, for any scam: https://www.scamwatch.gov.au/report-a-scam
- ReportCyber, if you lost money, your personal information was stolen, or someone has access to your device, network or account without your consent, through ASD's cybercrime help page: https://www.cyber.gov.au/guidance/help-during-a-cybercrime
- IDCARE, if your personal information is at risk: https://www.idcare.org/
- State and territory consumer protection agencies, if the caller impersonates an Australian business: https://consumer.gov.au/consumers/consumer-protection-agencies
- Google, for a Google Sites page: use "Report abuse" on the page itself.
- US Federal Trade Commission: https://reportfraud.ftc.gov/
- FBI Internet Crime Complaint Center (IC3): https://www.ic3.gov/home/filecomplaint
