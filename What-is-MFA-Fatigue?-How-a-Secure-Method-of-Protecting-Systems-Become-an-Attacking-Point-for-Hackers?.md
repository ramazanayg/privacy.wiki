# Understanding MFA Fatigue: How Attackers Turn Security Against Us

Multi-factor authentication (MFA) has long been viewed as a cornerstone of account security. But in recent years, attackers have learned to weaponize it. A growing tactic known as MFA fatigue—also called push bombing or MFA spamming—exploits human behavior rather than technical flaws, overwhelming users with endless authentication prompts until they accidentally (or out of frustration) approve one. [[cybersecur...siders.com]](https://www.cybersecurity-insiders.com/what-is-a-multi-factor-authentication-mfa-fatigue-cyber-attack/), [[xcitium.com]](https://www.xcitium.com/blog/web-security/mfa-fatigue-attacks/)

## What Is MFA Fatigue?

MFA fatigue occurs when cybercriminals bombard a user with repeated MFA push notifications. These notifications are usually sent to the user’s phone or authentication app and are originally intended to verify identity securely. However, when misused as a psychological attack, the constant alerts can cause annoyance, confusion, and ultimately accidental approval. [[resilience...orward.com]](https://resilienceforward.com/mfa-fatigue-attacks-and-how-to-avoid-them/)

Attackers don’t need advanced hacking techniques. They just need the user’s password—typically stolen through phishing, credential stuffing, or data breaches. Once they have the login credentials, they repeatedly attempt authentication, triggering a stream of unauthorized push notifications on the victim’s device. [[xcitium.com]](https://www.xcitium.com/blog/web-security/mfa-fatigue-attacks/), [[beyondtrust.com]](https://www.beyondtrust.com/resources/glossary/mfa-fatigue-attack)

## How MFA Fatigue Attacks Work

The typical MFA fatigue attack chain includes:

1. **Credential Compromise**

An attacker starts by acquiring a username and password—often through phishing, leaked credential databases, or malware. Without these, they cannot trigger MFA prompts. [[cybersecur...siders.com]](https://www.cybersecurity-insiders.com/what-is-a-multi-factor-authentication-mfa-fatigue-cyber-attack/), [[strongdm.com]](https://www.strongdm.com/blog/mfa-fatigue-attack)

2. **Repeated Login Attempts**

Using stolen credentials, the attacker attempts login repeatedly, generating dozens or even hundreds of MFA approval requests. These may arrive late at night, during work, or at random intervals to maximize annoyance and pressure. [[cybersecur...siders.com]](https://www.cybersecurity-insiders.com/what-is-a-multi-factor-authentication-mfa-fatigue-cyber-attack/), [[xcitium.com]](https://www.xcitium.com/blog/web-security/mfa-fatigue-attacks/)

3. **Psychological Exploitation**

The goal is to wear the user down through:
•	Alert fatigue
•	Confusion (“Is this a system glitch?”)
•	Stress or panic
•	Social engineering (e.g., fake IT calls encouraging approval) [[xcitium.com]](https://www.xcitium.com/blog/web-security/mfa-fatigue-attacks/), [[resilience...orward.com]](https://resilienceforward.com/mfa-fatigue-attacks-and-how-to-avoid-them/)

4.** Accidental Approval**

Eventually, users tap “Approve” just to stop the flood of notifications. This gives the attacker full account access, enabling them to escalate privileges, disable security settings, exfiltrate data, or deploy ransomware. [[xcitium.com]](https://www.xcitium.com/blog/web-security/mfa-fatigue-attacks/)

## Real World Example

A well known case occurred in 2022 when attackers used persistent MFA prompts to breach Uber’s internal systems by pressuring an employee into approving a fraudulent login. The incident revealed the vulnerability of push based MFA against psychological tactics. [[cybersecur...siders.com]](https://www.cybersecurity-insiders.com/what-is-a-multi-factor-authentication-mfa-fatigue-cyber-attack/)

## Why MFA Fatigue Is Increasing

As MFA adoption grows across banks, enterprises, and cloud platforms, attackers no longer attempt to bypass encryption—they bypass the user. The simplicity and high success rate make MFA fatigue one of the fastest growing account takeover techniques. [[xcitium.com]](https://www.xcitium.com/blog/web-security/mfa-fatigue-attacks/), [[resilience...orward.com]](https://resilienceforward.com/mfa-fatigue-attacks-and-how-to-avoid-them/)
Contributing factors include:

•	Reliance on simple “Approve/Deny” prompts with little contextual information
•	User distraction and notification overload
•	Social engineering targeting stressed or busy employees [[xcitium.com]](https://www.xcitium.com/blog/web-security/mfa-fatigue-attacks/)

## How to Defend Against MFA Fatigue

Organizations can dramatically reduce MFA fatigue risk by implementing modern, context-rich, and phishing-resistant authentication protections:

1. **Enable Number Matching**

Instead of blind approvals, users must enter a code shown on the login screen. This stops accidental clicks. [[cybersecur...siders.com]](https://www.cybersecurity-insiders.com/what-is-a-multi-factor-authentication-mfa-fatigue-cyber-attack/)

2. **Move Toward Phishing Resistant MFA**

FIDO2/WebAuthn and PKI-based methods use cryptographic authentication that cannot be relayed or spoofed. Even if users fall for a phishing link, attackers still cannot authenticate. [[resilience...orward.com]](https://resilienceforward.com/mfa-fatigue-attacks-and-how-to-avoid-them/)

3. **Provide User Awareness Training**
Educate users to report unexpected MFA prompts and never approve login requests they did not initiate. [[cybersecur...siders.com]](https://www.cybersecurity-insiders.com/what-is-a-multi-factor-authentication-mfa-fatigue-cyber-attack/)

4. **Monitor and Rate Limit MFA Prompts**

Security systems should detect repeated failed MFA attempts and automatically block or flag suspicious activity. [[xcitium.com]](https://www.xcitium.com/blog/web-security/mfa-fatigue-attacks/)

5. **Use Adaptive and Risk Based MFA**

Modern authentication systems can detect unusual login locations, device anomalies, or impossible travel, prompting stronger verification. [[loginradius.com]](https://www.loginradius.com/blog/identity/mfa-fatigue-attacks-prevention)

## Conclusion

MFA remains a valuable security measure, but push based MFA is increasingly vulnerable to psychological manipulation. MFA fatigue attacks demonstrate that security must evolve to protect not just systems, but human behavior. By adopting phishing resistant MFA, improving user awareness, and implementing smarter prompt controls, organizations can stay ahead of attackers who exploit the weakest link—the overwhelmed user.