# Hi, I'm jb 👋

**Security architect and incident responder. Builder of programs, breaker of lab servers.** Ypsilanti, Michigan.

**Full site:** [jasonbrown.us](https://jasonbrown.us)

I have spent twenty-plus years in cybersecurity, moving between hands-on incident response and the slower work of building programs that last. I like roles with room to build and transform. I write, I speak, and I learn most by taking things apart at home.

```python
# whoami.py
from dataclasses import dataclass, field

@dataclass
class Person:
    name: str = "jb"
    role: str = "Senior IT Information Security Architect"
    employer: str = "Gentherm"
    background: list[str] = field(default_factory=lambda: [
        "Linux and Red Hat (former RHCE)",
        "Network and systems engineering",
        "GRC and program building",
        "Incident response",
        "Red team and blue team",
        "OT/ICS security",
        "Consulting, from SMB to $3B+ enterprise",
        "Teaching and writing",
    ])
    degree: str = "MSc, Information Systems Management"
    school: str = "Ferris State University"
    shell: str = "Ubuntu daily driver, Fedora/RHEL when it matters"
    frameworks: list[str] = field(
        default_factory=lambda: ["PCI DSS", "NIST CSF 2.0", "NIST RMF"]
    )
```

## What I do

- **Architecture:** Microsoft 365, Entra and hybrid AD.
- **Keys and PKI:** hardware-backed key management across AWS CloudHSM, YubiHSM and Nitrokey HSM, with YubiKey and FIDO2 for the people side.
- **Incident response:** especially AiTM and business email compromise.
- **Programs and governance:** policy, risk assessments, board reporting.
- **OT and ICS:** segmentation and visibility for manufacturing environments.

## Where I've worked

| Years | Where | Role |
| --- | --- | --- |
| 2026 to now | Gentherm | Senior IT Information Security Architect |
| 2021 to 2026 | Aebi Schmidt Group (formerly The Shyft Group) | Head of IT Security, North America |
| 2018 to 2021 | Aptiv | Risk and Compliance Manager |
| 2015 to 2018 | Merit Network | Chief Information Security Officer |
| 2012 to 2015 | State of Michigan | Enterprise Security Architect |
| 2012 to 2013 | Lansing Community College | Adjunct Faculty (intro Linux course) |
| 2010 to 2012 | Millbrook Printing Company | Senior Systems Engineer |
| 2007 to 2010 | Ferris State University | Systems Administrator, earlier Network Technician |

Highlights: took a manufacturer's cybersecurity maturity from 0.49 to 2.49 on a 5.0 scale in three years, and founded a CISO-as-a-Service program that grew from one pilot to 15 clients.

## Tools I reach for

Microsoft 365 · Entra ID · CrowdStrike · Rapid7 · Armis · YubiKey / FIDO2 · YubiHSM · Nitrokey HSM · AWS CloudHSM · PKI · Python · GitHub CI · Linux · SELinux

**Compliance range:** NIST CSF 2.0 · NIST RMF · NIST 800-53 · PCI DSS · FISMA · FedRAMP · CJIS · IRS Pub 1075 · CMMC / ITAR · SOX · GDPR · CCPA

## Things I've built

Small tools, mostly Python.

- [pymydb](https://github.com/jasonbrown17/pymydb): simplifies MySQL backups.
- [ssh-key-generation](https://github.com/jasonbrown17/ssh-key-generation): scripted SSH key creation.
- [py-backup](https://github.com/jasonbrown17/py-backup): a backup script, part of a long run of backup tooling.
- [dns](https://github.com/jasonbrown17/dns): DNS tooling.
- [cryptoprices](https://github.com/jasonbrown17/cryptoprices): crypto prices pulled by script.

## Find me

- Website: [jasonbrown.us](https://jasonbrown.us)
- LinkedIn: [jasonbrown17](https://www.linkedin.com/in/jasonbrown17/)
- A regular speaker on practical security leadership.

## Writing

- [The Need For Enterprise Risk Management](https://www.cioapplications.com/leadership-perspective/the-need-for-enterprise-risk-management-nid-11174.html), in CIOApplications: why the new Govern function in NIST CSF 2.0 puts enterprise risk management at center stage.
- [Protecting Your Secrets](https://www.enterprisesecuritymag.com/leadership-perspective/protecting-your-secrets-nid-3538-cid-111.html), in Enterprise Security Magazine: the credentials and encryption keys that guard sensitive data matter as much as the data itself.
- [Driving Safety through Secure Infotainment Systems](https://automotive-tech.autotechoutlook.com/cxoinsight/driving-safety-through-secure-infotainment-systems-nwid-1805.html), in Auto Tech Outlook: why infotainment firmware updates need signature checks, and why the private signing key has to be protected, for example in a hardware security module.

## Blog

- [Evaluating Continuous Improvement](https://jasonbrown.us/articles/evaluating-continuous-improvement/): showing continual improvement when you're audited against frameworks like the NIST CSF.
- [Building a Successful Cybersecurity Program](https://jasonbrown.us/articles/building-a-successful-cybersecurity-program/): executive buy-in, choosing a framework, auditing, and building a roadmap.
- [Writing Policies, Standards, and Procedures for Your Next IT Assessment](https://jasonbrown.us/articles/writing-policies-standards-and-procedures/): getting your documentation ready for an assessment.
- [Preparing for your next incident](https://jasonbrown.us/articles/preparing-for-your-next-incident/): tabletop exercises, live-action scenarios and a silent observer.

## Talks and media

- [From Firefighting to Strategy](https://www.youtube.com/watch?v=v_zGWhgo59E), on the Blue Dragon podcast (Cyber Governance Europe, 2025): my NIST CSF 2.0 book, the Govern function, and moving security from an IT problem to a business strategy.
- [Security in AI with Jason Brown](https://itinthed.com/31373/security-in-ai-with-jason-brown-it-in-the-d-474/), on the IT in the D podcast: AI and security, my cybersecurity handbook, and the basics of malware, ransomware and identity management.
- [Cyber Review: Executive's Cybersecurity Program Handbook](https://www.youtube.com/watch?v=mxaP9hKJkHc), a short interview with Cyber Material about my book.
- [Experts say anyone can be watching, here's how to protect your home security systems](https://www.youtube.com/watch?v=21ld4WwwY3A), my interview on WXYZ Channel 7 Detroit about the risks of connecting security cameras directly to the internet.

More talks, interviews and podcasts are on [jasonbrown.us](https://jasonbrown.us).

## Books

- [**Unveiling the NIST Cybersecurity Framework 2.0**](https://www.amazon.com/dp/183546307X)
- [**Executive's Cybersecurity Program Handbook**](https://www.amazon.com/dp/B0BQN5WR71): A Comprehensive Guide to Building and Operationalizing a Complete Cybersecurity Program
