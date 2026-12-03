# Cyber Security

The security area of the MSc catalogue. It covers offensive technique, defensive engineering, and the legal and digital-forensic dimension.

```text
Foundations        Introduction to Cyber Security
Attacks            Information Security: Attacks and Defense
                   Reverse Engineering and Malware Analysis
                   Digital Investigation and Forensics
Advanced           Security and Privacy in AI Systems
                   Legal Protection of Digital Property
Research           Topic in Information Security
```

## Introduction to Cyber Security

**Portfolio project.** [AgentShield](../../projects/README.md) builds on this material.

**What it is.** The entry point to the area: the security mindset, the threat landscape, and the vocabulary used across the rest of the field.

**What you should be able to do afterwards.**
- Threat model a system you have not seen before
- Explain the common vulnerability classes and their root causes
- Evaluate a security control and know its limitations
- Write secure code in the language you use

**Core topics.**
- Security models: the CIA triad, authentication, authorisation, accounting
- Vulnerability classes: injection, XSS, CSRF, SSRF, path traversal, deserialisation, integer overflow
- Memory safety and the case for memory-safe languages
- Cryptographic primitives in use and their failure modes
- Network attacks: sniffing, spoofing, man-in-the-middle, DDoS
- Web security: same-origin policy, CSP, cookie flags
- Binary security basics: the stack, the heap, and control flow hijacking
- Fuzzing and static analysis
- Secure development lifecycle
- Incident response and the role of the SOC
- Vulnerability disclosure and responsible disclosure

**Hands-on exercise.** Take a deliberately vulnerable application, find and exploit at least five vulnerabilities of different classes, then fix each in code and explain the fix. Finish with a written threat model of the fixed system.

**Resources.**
- [MIT 6.858 Computer Systems Security](https://pdos.csail.mit.edu/6.858/2023/) — lectures, labs, and guest talks
- [MIT 6.858 OCW lecture notes](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — free, hands-on labs
- [The Web Application Hacker's Handbook](https://www.wiley.com/en-us/The+Web+Application+Hacker%27s+Handbook%2C+2nd+Edition-p-9781118026472)

## Information Security: Attacks and Defense

**What it is.** The offensive-defensive pair. How attacks work in detail, and what actually defends against them. More technical and more hands-on than the introduction.

**What you should be able to do afterwards.**
- Explain a working exploit's mechanism step by step
- Build a working exploit in a controlled environment
- Design a defence that defeats the class of attack, not just the instance
- Understand which attacks are theoretically possible and which are merely demonstrated

**Core topics.**
- Exploitation techniques: stack and heap overflows, use-after-free, format strings
- Return-oriented programming and modern mitigations: ASLR, DEP, stack canaries, CFI
- Return-to-libc, ROP chains, and their evasion
- Web exploitation in depth: SQL injection, template injection, prototype pollution
- Authentication and session attacks: credential stuffing, fixation, token replay
- Privilege escalation and lateral movement
- Network attacks: ARP spoofing, DNS poisoning, rogue DHCP
- TLS attacks: downgrade, certificate misissuance, implementation flaws
- Advanced persistent threats and lateral movement
- Detection: signatures, heuristics, behavioural analytics
- Defence in depth, least privilege, and secure defaults
- Red team and blue team workflows

**Hands-on exercise.** In a legal, isolated lab environment, complete a structured exploitation chain: initial access, privilege escalation, lateral movement, and exfiltration simulation. Write the full walkthrough with mitigations for each step, then verify the mitigations close the chain.

**Resources.**
- [MIT 6.858 labs](https://pdos.csail.mit.edu/6.858/2024/)
- [The Shellcoder's Handbook](https://www.wiley.com/en-us/the-shellcoder's-handbook-discovering-and-exploiting-security-holes-2nd-edition-p-9780470080238)
- [pwn.college binary exploitation track](https://pwn.college/intro-to-cybersecurity/binary-exploitation/)
- [cryptohack](https://cryptohack.org/) — crypto challenges
- [CTF Wiki](https://ctf-wiki.org/) — free, comprehensive
- [CSAW CTF writeups](https://github.com/ctfs)
- [PortSwigger Academy](https://portswigger.net/web-security)

## Reverse Engineering and Malware Analysis

**What it is.** Taking a binary apart and understanding what it does. The skill behind reverse engineering, malware analysis, and much of vulnerability research.

**What you should be able to do afterwards.**
- Disassemble a binary and reconstruct its logic
- Recognise the structures and patterns of compiled code
- Trace execution dynamically and find the interesting behaviour
- Analyse a sample safely and extract indicators

**Core topics.**
- Binary formats: ELF, PE, Mach-O
- Static analysis: disassembly, decompilation, control flow graphs
- Calling conventions and stack frames
- Compiler idioms and their recognition
- Dynamic analysis: debuggers, tracing, hooking
- Obfuscation: packing, anti-debug, control flow flattening
- Malware families and their behaviour: ransomware, loaders, backdoors
- Command and control and network indicators
- Extracting indicators of compromise
- Memory forensics
- Legal and ethical boundaries of the work

**Hands-on exercise.** Analyse a set of deliberately obfuscated binaries in a sandbox. For each, produce a behaviour report: what it does, how it hides it, what it talks to, and what indicators you would extract for detection.

**Resources.**
- [how2heap](https://github.com/shellphish/how2heap) — heap exploitation techniques, each verified against a specific glibc version
- [Reverse Engineering for Beginners](https://beginners.re/) — free book
- [The Ghidra book](https://www.ghidrabook.com/) — free
- [Practical Reverse Engineering](https://www.wiley.com/en-us/Practical+Reverse+Engineering%3A+x86%2C+x64%2C+ARM%2C+Windows+Kernel%2C+Reversing+Tools%2C+and+Obfuscation-p-x000714736)
- [FIRST Malware Analysis Framework](https://www.first.org/global/sigs/malware/ma-framework/) — static, behavioural, and code analysis, with lab design guidance
- [YARA rules documentation](https://yara.readthedocs.io/en/stable/)

## Digital Investigation and Forensics

**What it is.** Post-incident investigation: how to establish what happened, from disk images to network captures to logs.

**What you should be able to do afterwards.**
- Preserve and acquire evidence correctly, with a defensible chain of custody
- Recover deleted and hidden data
- Timeline an incident from multiple evidence sources
- Write an investigation report that stands up to scrutiny

**Core topics.**
- Legal framework and authorisation for investigations
- Evidence acquisition and chain of custody
- Disk forensics: partitions, file systems, deleted file recovery
- Memory forensics: process and network state
- Network forensics: packet capture analysis
- Log analysis and timeline reconstruction
- Browser and application forensics
- Mobile device forensics
- Anti-forensics techniques
- Attribution: what evidence supports what conclusion
- Investigative reporting and testimony
- Incident response lifecycle

**Hands-on exercise.** Work a complete incident from disk image to report: acquire the image, recover the relevant artefacts, build a timeline, identify the intrusion vector, and write a report with confidence levels on each conclusion.

**Resources.**
- [SANS Digital Forensics and Incident Response resources](https://www.sans.org/)
- [Practical Windows Forensics lab](https://github.com/bluecapesecurity/PWF) — build a Windows forensic image and work through a real incident
- [Volatility 3 documentation](https://volatility3.readthedocs.io/)
- [Autopsy](https://www.autopsy.com/) — free forensic suite
- [Digital Forensics and Incident Response (Johansen)](https://www.packtpub.com/en-gb/product/digital-forensics-and-incident-response-9781803238678)

## Legal Protection of Digital Property

**What it is.** Intellectual property law as it applies to software, content, and data.

**What you should be able to do afterwards.**
- Choose a licence for a project and defend the choice
- Understand what copyright does and does not protect in software
- Recognise when a use infringes, and when it does not
- Structure a collaboration to avoid IP disputes

**Core topics.**
- Copyright: what is protectable in code, in documentation, in interfaces
- Software patents: the landscape, and how they differ from copyright
- Open source licences: MIT, BSD, Apache, GPL, AGPL, LGPL, and their obligations
- Copyleft and the derivative-work question
- Trademark and trade dress in software
- Trade secrets and their protection
- Employee and contractor IP assignment
- Academic and industrial research collaboration
- Content licensing and fair use
- Database rights and data protection as distinct regimes
- Litigation basics and settlement
- Practical risk management

**Resources.**
- [Choose a License](https://choosealicense.com/) — practical guidance
- [GitHub's licensing guide](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)
- [Creative Commons licences](https://creativecommons.org/share-your-work/cclicenses/)
- [Software Freedom Law Center](https://www.sfconservancy.org/) — copyleft explained
- [Stanford Copyright and Fair Use Centre](https://fairuse.stanford.edu/)
- [EFF Coders](https://www.eff.org/issues/coders)

## Topic in Information Security

**What it is.** A research seminar following the current security literature. Expect to read and present recent papers, and to argue positions.

**How to use it well.** Choose papers from areas you want to be credible in. The reviews you write here become useful when you go to industry interviews or conference talks.

**Resources.**
- [arXiv cs.CR recent listings](https://arxiv.org/list/cs.CR/recent)
- [USENIX Security Symposium proceedings](https://www.usenix.org/conferences/byname/1082)
- [IEEE Symposium on Security and Privacy](https://www.ieee-security.org/TC/SP-Index.html)
- [Google Project Zero blog](https://googleprojectzero.blogspot.com/)
- [CISA advisories](https://www.cisa.gov/news-events/cybersecurity-advisories)

## Security and Privacy in AI Systems

**What it is.** Covered in detail in the [AI and Machine Learning](../ai-ml/) section. Included here because it is a natural bridge between the two areas, and the combination of security background plus AI coursework is a strong combination in the job market.

**Recommended order.** Take *Introduction to Cyber Security* first, then *Security and Privacy in AI Systems*. The reverse order leaves too many gaps.

---

**Continue reading.** [Structure and Streams](../structure/) · [AI and Machine Learning](../ai-ml/) · [Projects](../../projects/)
