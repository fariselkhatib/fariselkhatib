# Faris Elkhatib

DFIR consultant. I work incident response: figuring out how someone got in, what they touched, and what the client needs to do about it.

Most of my cases have been ransomware, M365 / Entra account takeovers, and insider threats, usually in big enterprise environments. I've worked intrusions tied to Scattered Spider, Cl0p, Medusa and Akira. Day to day that means Windows artifacts, EDR telemetry, identity logs, and cloud logs, and then writing it up so both the security team and the executives understand it.

## Stuff I've built

Tools and hunts I'd want on the first day of a case. Everything runs on fake data, so you can clone it and try it.

- **[artex-hunting](https://github.com/fariselkhatib/artex-hunting)**: detections for ARTEX, the AI pentest framework attackers started using in 2026. The useful part is the behavior analyzer, because they rotate user-agents and IPs constantly.
- **[detection-as-code](https://github.com/fariselkhatib/detection-as-code)**: Sigma rules for ransomware and BEC activity, each tested against attack and benign events in CI and converted to Splunk and KQL.
- **[m365-incident-hunting](https://github.com/fariselkhatib/m365-incident-hunting)**: KQL for M365 takeovers (spray, inbox rules, OAuth consent, MFA changes) plus one query that chains them per user.
- **[cloudtrail-ir-lab](https://github.com/fariselkhatib/cloudtrail-ir-lab)**: CloudTrail triage and a playbook for a leaked AWS key.
- **[windows-artifact-triage](https://github.com/fariselkhatib/windows-artifact-triage)**: merges EVTX and Prefetch exports into one UTC timeline and flags any time it had to guess the timezone.

No client data, IOCs or internal tools in any of these.

## What I work with

Windows forensics (Prefetch, Amcache, SRUM, EVTX), Velociraptor, Magnet AXIOM, X-Ways, CrowdStrike Falcon, Defender for Endpoint, Splunk, Sentinel, KQL, Sigma, Python, PowerShell, Entra ID / M365, AWS CloudTrail.

Certs: CCNA, CrowdStrike Certified Falcon Responder (CCFR), CrowdStrike Certified Identity Specialist (CCIS).

## Contact

[LinkedIn](https://www.linkedin.com/in/faris-elkhatib/) · FarisElkhatib.fm@gmail.com
