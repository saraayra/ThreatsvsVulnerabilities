# Week 1: Threats vs Vulnerabilities

| | |
|---|---|
| **Author** | Sara Ayra |
| **Module** | IKB21403 Vulnerability Analysis, Week 1 |

## Definitions

A **threat** is a potential event, actor, or action that could cause harm to a system — something or someone that *wants* to cause damage, or could cause damage by accident. Threats exist independently of any specific system: a hacker, a piece of malware, a disgruntled employee, or even a natural disaster are all threats, whether or not a given system is exploitable.

A **vulnerability** is a weakness in a system, process, or control that a threat can exploit to cause that harm. Vulnerabilities are properties of the system itself — outdated software, weak passwords, misconfigurations, or missing input validation. A vulnerability with no threat to exploit it is low-risk; a threat with no vulnerability to exploit has no way in.

**Risk** is what results when a threat meets a vulnerability it can exploit: `Risk ≈ Threat × Vulnerability × Impact`. This is why both concepts matter separately — closing a vulnerability reduces risk even if the threat remains, and detecting/deterring a threat reduces risk even if the underlying weakness isn't fully fixed.

| | Threat | Vulnerability |
|---|---|---|
| **What it is** | The source or method of potential harm | The weakness that allows the harm to happen |
| **Origin** | External or internal actor, or an event | A flaw in the system, process, or people |
| **Example** | Phishing email, ransomware, insider | Unpatched server, weak password policy |
| **Can exist without the other?** | Yes — a threat can exist with no exploitable weakness | Yes — a weakness can exist with no active threat targeting it |

## Scenario Analysis

| No | Scenario | Category | Reasoning |
|----|----------|----------|-----------|
| 1 | An employee receives an email from "HR Department" asking to verify their login details via a link. | Threat | Phishing — an external malicious attempt to trick a user into revealing credentials. |
| 2 | A company server is running Windows Server 2012, which no longer receives security updates. | Vulnerability | Outdated/unpatched software — an exploitable weakness due to lack of updates. |
| 3 | A developer accidentally uploads API keys to a public GitHub repository. | Vulnerability | Sensitive information exposure due to misconfiguration or human error. |
| 4 | A hacker uses a botnet to flood a website with traffic until it becomes unavailable. | Threat | DDoS (Distributed Denial of Service) — an active external attack. |
| 5 | The firewall in a branch office is misconfigured to allow all inbound traffic. | Vulnerability | Weak configuration that could be exploited. |
| 6 | An insider copies confidential customer data onto a personal USB drive. | Threat | Insider threat — intentional malicious activity by an authorized person. |
| 7 | The organization's password policy allows users to set "12345" as their password. | Vulnerability | Weak access control due to poor policy enforcement. |
| 8 | Cybercriminals send ransomware through email attachments to multiple employees. | Threat | Ransomware — a direct cyberattack designed to cause harm and demand payment. |
| 9 | A company website doesn't validate user input in its contact form, allowing malicious SQL commands. | Vulnerability | SQL injection risk — poor input validation exposes the system. |
| 10 | Attackers use fake job advertisements on social media to trick users into sharing personal data. | Threat | Social engineering — psychological manipulation to extract sensitive information. |

## Summary

Across the 10 scenarios, a clear pattern emerges: **threats are the "who/what" that acts**, while **vulnerabilities are the "why it worked."** Five scenarios (1, 4, 6, 8, 10) describe an actor or method actively attempting harm — phishing, DDoS, insider misuse, ransomware, and social engineering — and are classified as threats. The other five (2, 3, 5, 7, 9) describe a weakness in the system or its configuration — outdated software, exposed secrets, open firewall rules, weak password policy, and missing input validation — and are classified as vulnerabilities.

A useful way to tell them apart in practice: ask *"is this something attacking the system, or something wrong with the system that makes an attack possible?"* If it's an external or internal actor/method taking action, it's a threat. If it's a flaw, gap, or weakness waiting to be exploited, it's a vulnerability.

The pairing also matters for defense. Most vulnerabilities in this list map to a specific threat that would exploit them — e.g. the weak password policy (7) is what makes credential-stuffing or brute-force threats effective, and the unvalidated input field (9) is what makes an SQL injection attack possible. Fixing the vulnerability (patching, enforcing stronger passwords, validating input, restricting firewall rules, auditing exposed secrets) reduces risk even if the underlying threat actor never goes away — which is why vulnerability management is a continuous process, not a one-time fix.
