# Man-in-the-Middle (MITM) Attacks

**Academic research | Cybersecurity I | Fall 2026**

## Scope

This report adapts my ten-slide classroom presentation into a technical overview of communication interception, associated risks, warning signs and defensive measures. It is research documentation, not a record of a practical penetration test.

## Overview

A man-in-the-middle attack occurs when an unauthorized intermediary intercepts communications between parties that believe they are communicating directly. Depending on the protections in place, the intermediary may observe or alter transmitted information.

```mermaid
flowchart LR
    A[Client] --> B[Unauthorized intermediary]
    B --> C[Destination]
    C --> B
    B --> A
```

## Common techniques

| Technique | Security concern |
| --- | --- |
| ARP spoofing | Misleading local network address mappings can redirect traffic. |
| DNS spoofing | False name resolution can direct users toward unintended destinations. |
| Rogue Wi-Fi | An untrusted access point can expose users to interception risks. |
| Session hijacking | Compromised session identifiers can enable unauthorized session access. |
| SSL stripping | Downgrading a connection can undermine transport encryption. |
| Packet interception | Unprotected traffic may reveal sensitive information. |

## Potential impact

- Exposure of credentials, session cookies, messages and financial information.
- Unauthorized modification of communications.
- Loss of confidentiality and integrity.

## Warning signs

Unexpected certificate or security warnings, unfamiliar wireless networks, unusual redirects, repeated login prompts and abnormal connection behavior may warrant investigation. These indicators do not independently prove that interception has occurred.

## Defensive mitigation

| Control | Purpose |
| --- | --- |
| HTTPS and certificate validation | Protect traffic in transit and authenticate the destination when correctly configured. |
| Trusted wireless networks | Reduce exposure to rogue access points. |
| Software updates | Address known vulnerabilities in devices and applications. |
| Multifactor authentication | Reduce some risks associated with stolen passwords; it does not prevent every session hijacking attack. |
| Security awareness | Encourage verification of network names and appropriate responses to warnings. |

## Conclusion

MITM attacks threaten the confidentiality and integrity of communications. Properly authenticated encryption, trusted connections, device maintenance and awareness provide complementary layers of protection.

## Source and limitations

Adapted from my academic presentation, *Man in The Middle Attacks*, completed for Cybersecurity I at Butler County Community College in Fall 2026. The original presentation covered attack concepts, common techniques, potential data exposure, warning signs and prevention. This written adaptation adds explanatory context and qualifications. No experimental results, live attack execution or independently verified case studies are claimed.
