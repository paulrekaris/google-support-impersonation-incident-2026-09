# Google Support impersonation: a social engineering incident record

[![Licence: CC BY 4.0](https://img.shields.io/badge/Licence-CC_BY_4.0-blue)](https://creativecommons.org/licenses/by/4.0/) [![ORCID](https://img.shields.io/badge/ORCID-0009--0000--1338--9578-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0000-1338-9578) [![About the author](https://img.shields.io/badge/About-the_author-green)](#about-the-author) [![Type: incident record](https://img.shields.io/badge/Type-Incident_record-lightgrey)](incident-record.md) ![Incident: September 2026](https://img.shields.io/badge/Incident-September_2026-lightgrey) [![Standards referenced: ISO 27035, OVIC VPDSS, ASD ISM](https://img.shields.io/badge/Standards_referenced-ISO_27035%2C_OVIC_VPDSS%2C_ASD_ISM-lightgrey)](standards-mapping.md) ![Last updated: December 2026](https://img.shields.io/badge/Last_updated-December_2026-lightgrey) [![Cite this record](https://img.shields.io/badge/Cite-this_record-lightgrey)](#how-to-cite)

In September 2026 someone rang me claiming to be from Google Support. The caller said a financial services company whose newsletter I subscribe to had been breached. He already had my email address and phone number. I suffered no financial loss and found no sign that my account or data had been accessed. I later found that a similar scam had been reported in Switzerland. Details are in the [incident record](incident-record.md#assessment). This is a practical guide to handling calls like it and protecting your personal information. It uses my call as a case study of a personal cyber security incident.

Author: Paul Rekaris, independent researcher, Melbourne, Australia   
ORCID: https://orcid.org/0009-0000-1338-9578      
Last updated: 22 December 2026   

## Purpose

This guide is to help people spot a scam call and know what to do next.

The call I received ended well, but the impact could have been high. If I had given my password and a code, the caller could have taken over my email account. From there he could have read my messages, reset the passwords on my other accounts and pretended to be me.

This can happen to anyone. In March 2025 Troy Hunt, the Australian security expert who runs the Have I Been Pwned website, [entered his password and a one-time code on a fake page](https://www.troyhunt.com/a-sneaky-phish-just-grabbed-my-mailchimp-mailing-list/) after receiving a phishing email. About 16,000 records from his mailing list were taken. He wrote that he was jet lagged and tired, and that the message created just enough urgency.

I have written it up in detail because a real example is easier to learn from than general advice, and because [Google warns about this type of call](https://support.google.com/faqs/answer/17170932).

Most readers only need the [response guide](response-guide.md). The other two files are there for anyone who wants the detail, such as people who advise others on scams or work in security or policy.

This is not legal, financial or security advice (see the [disclaimer](#disclaimer)). It does not show how common this method is, or that the company the caller named was breached.

## Contents

- **Start here:** [response-guide.md](response-guide.md): what to do if you get a call like this, grouped by urgency, how to handle unknown numbers, and where to report.
- **To print:** [scam-call-checklist.pdf](scam-call-checklist.pdf): a one-page checklist to keep by the phone or share.
- **To fill in:** [suspicious call form](https://paulrekaris.github.io/google-support-impersonation-incident-2026-09/scam-call-form.html): answer two questions and get the steps that apply to you.
- **The example:** [incident-record.md](incident-record.md): timeline, the Google email, warning signs, what I did, assessment, indicators, risks and lessons learnt.
- **Background:** [standards-mapping.md](standards-mapping.md): how the response compares with ISO, OVIC, ASD and PSPF guidance, plus definitions and references.

## Summary

On 12 September 2026 I received an international call showing a New York number, which may have been spoofed. The caller sounded extremely polished and well spoken. He gave a name, claimed to be from Google Support and told me there had been a data breach at a financial services company whose newsletter I subscribe to. He told me to expect an email from Google. A genuine Google "Verify recovery email" message arrived about a minute later, from a Gmail account I do not know, asking to use my address as its recovery email. He then sent me to a Google Sites page described as a portal for the matter. I entered my email address and nothing else. He pressed me to act quickly. He wanted me to log in and tell him what I saw, but his reason was unclear, and when I asked him to explain, his answer did not add up. When the page asked for my password, I became suspicious, placed the caller on hold and inspected the link. I then told him I was not comfortable entering my password and said I was going to hang up. I gave no password, verification code or financial information, and no personal information beyond my email address.

I ended the call, removed my address from that account, checked my account for unauthorised activity and found none, and reported the incident to Google, Scamwatch, the US Federal Trade Commission, the FBI's Internet Crime Complaint Center and the company the caller had named.

## Scope and limits

This is a case study of a single incident. It aims to raise awareness of this type of scam and to suggest practical ways to respond.

Original correspondence, screenshots and supporting evidence are retained privately by me and are not included here. Personal and potentially identifying information about third parties has been withheld.

The caller named a financial services company whose newsletter I subscribe to. I have withheld its name for privacy and security reasons. I hold no evidence of a data breach at the company in 2026, and none has been confirmed to me. I only have the caller's word for it.

One known leak could explain how the caller linked me to the company. In 2022 the company emailed me to say that my email address had been leaked when its email provider was compromised. It said the data included my first name, my email address, in some cases a city, and how I joined the list. That fits the caller's story, but it does not show that this leak is where he got my details, because leaked lists can be copied and sold widely. I hold the notice privately.

I do not know how the caller had my phone number. The company's email to me did not list phone numbers. A separate notice it issued in 2022, about another supplier, did list them, but I do not believe I gave the company my number and cannot verify it. Another leaked or scraped source, or a public listing, is possible, and I have not tested them.

The ISO, OVIC, ASD and NIST references in [standards-mapping.md](standards-mapping.md) help structure the review. I do not claim to operate an information security management system or conform to any standard.

OVIC defines an information security incident as one or more related, identified security events that can harm an organisation, its assets or individuals, or compromise its operations. The call, the fake page and the recovery-email request were related events that could have harmed me, so I treat this as an incident. It did not affect public sector information.

## How to cite

Rekaris, P. (2026). Google Support impersonation: a social engineering incident record. GitHub. https://github.com/paulrekaris/google-support-impersonation-incident-2026-09

The citation details are also held in [CITATION.cff](CITATION.cff).

## About the author

Paul Rekaris is a Melbourne-based governance and policy professional. He has worked in information security policy, IT governance and regulatory compliance across government, higher education and financial services, including policy aligned with the Victorian Protective Data Security Standards.

ORCID: https://orcid.org/0009-0000-1338-9578

## Disclaimer

This record is general information, based on one person's experience. It is not legal, financial or security advice, and it does not take your circumstances into account. Before acting on anything here, get advice from a qualified professional or contact the relevant organisation directly.

I have taken care to be accurate as at the date above, but laws, guidance, contact details and links change. I accept no liability for any loss arising from reliance on this record.

The organisations and standards named here have not reviewed or endorsed this record.

Google is named only to describe what happened. The caller impersonated Google and used another company's name as a pretext. I do not suggest that either organisation took part in, caused or knew about this scam. Google and other product names are trade marks of their owners.

## Licence

Text licensed under CC BY 4.0. Copyright 2026 Paul Rekaris.
https://creativecommons.org/licenses/by/4.0/

The standards and guidance cited remain the property of their owners.
