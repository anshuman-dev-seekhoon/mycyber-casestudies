# Phishing Investigation: When SPF Passes and Everything Looks Fine

## Incident Overview

This was a phishing campaign targeting an executive user at the organization. Multiple emails came in over a short window, all impersonating internal IT communications. The emails claimed there was an urgent issue with the user's mailbox and requested credential verification through an embedded link.

No attachments. No obvious red flags in the subject line. The sender address looked like it came from IT support, and when I first pulled up the email headers, SPF validation had passed. At first glance, this looked like it could've been legitimate internal communication.

It wasn't.

---

## What Initially Looked Legitimate

The sender address used a domain that was close enough to our actual domain to pass a quick visual check: `it-support@crestwaybunk.com` instead of `crestwaybank.com`. If you're moving fast through a queue, that typo doesn't jump out immediately.

The email itself was well-written. No broken English, no weird formatting. The tone matched what you'd expect from an IT notification — direct, slightly urgent, but not alarmist. It referenced "recent security updates" and "mailbox compliance," which are phrases our IT team actually uses.

And then there was the SPF pass. That's usually one of the first things I check when I'm triaging a suspected phishing email, and seeing it pass made me second-guess whether this was actually malicious. SPF is supposed to validate that the sending server is authorized by the domain owner, so when it passes, the assumption is that the email is coming from where it claims to be.

I almost dismissed this as a false positive.

---

## Indicators That Felt Off on Closer Inspection

What made me slow down was the Return-Path header. It didn't match the sender address domain. The `From:` field said `crestwaybunk.com`, but the `Return-Path` was pointing to a completely different domain that had no connection to us.

That inconsistency didn't make sense for legitimate internal mail. Our mail server configuration wouldn't allow that kind of mismatch.

I also expanded the full headers and noticed the originating IP was from a third-party email service provider, not our internal mail infrastructure. That should've been a harder indicator to miss, but it only became obvious once I started digging past the first layer.

The embedded link was the final confirmation. It was a shortened URL that redirected to a credential harvesting page designed to look like our corporate login portal. The page was hosted on a domain registered two weeks prior, with WHOIS privacy enabled.

---

## Why SPF Passing Was Misleading

The SPF check passed because the attacker *was* sending from a server authorized by the typo-squatted domain. SPF doesn't verify whether the domain itself is legitimate or trusted — it only checks whether the sending server is allowed to send mail on behalf of that domain.

In this case, the attacker registered `crestwaybunk.com`, configured SPF records for it, and sent mail through a service that was properly authorized under *that* domain. From a technical standpoint, everything was valid. From a security standpoint, it was completely fraudulent.

This is why SPF alone isn't enough. It validates the sending infrastructure, not the legitimacy of the sender. DMARC would've helped here, but even that assumes the receiving domain is properly checking alignment between the `From:` header and the domain in the SPF record.

I'd been relying too heavily on SPF as a trust signal, and this case made it clear that's a gap in my initial triage logic.

---

## Why Executive Users Change the Risk Profile

The target was a C-level executive. That changes everything.

Executives are high-value targets. They have access to sensitive data, financial approvals, and decision-making authority. A compromised executive account can lead to wire fraud, data exfiltration, or lateral movement into critical systems.

They're also more likely to be impersonated in business email compromise (BEC) attacks, and they're often less patient with security friction. That combination makes them both more vulnerable and more impactful if compromised.

In this case, the attacker knew who they were targeting. The email was personalized, and the timing suggested reconnaissance — likely scraped from LinkedIn or the company website. This wasn't a spray-and-pray phishing campaign. It was targeted.

---

## Detection Gaps I Noticed

Our email gateway didn't flag this because SPF passed and there were no known malicious indicators in the body or links at the time of delivery. The URL wasn't on any blocklists yet, and the domain was too new to have a reputation score.

We also didn't have strong visibility into newly registered lookalike domains. If we'd been monitoring for typo-squatted domains similar to ours, we could've caught `crestwaybunk.com` before it was ever used in an attack.

Our user awareness training also didn't prepare users to question emails where SPF passes. Most of our guidance focused on "look for red flags," but this email didn't have obvious ones. We need to shift toward teaching users to verify requests through a secondary channel, even when emails look legitimate.

---

## What I Would Do Differently in a Production SOC

In a real SOC environment, I'd push for automated alerting on emails sent to executives from external domains, even if they pass SPF. That's a low-noise signal that's worth reviewing manually.

I'd also want better integration with threat intelligence feeds that track newly registered domains similar to ours. Catching these domains early would allow us to preemptively block them before they're weaponized.

Finally, I'd document this case and share it with the security awareness team. Real examples are more effective than generic phishing simulations, and this one had just enough legitimacy to fool someone under time pressure.

---

## Key Lessons Learned

SPF passing doesn't mean an email is safe. It means the sending server is authorized by the domain — but it doesn't validate whether that domain is trustworthy.

Executive users need additional monitoring. They're targeted more frequently, and the impact of compromise is higher.

Detection is only part of the problem. If users don't know how to escalate suspicious emails — even ones that look legitimate — then our defenses depend entirely on automated systems catching everything. That's not realistic.

This case reminded me that phishing doesn't always look like phishing. Sometimes it looks like a Tuesday.
