---
date: '2026-12-22T06:52:18Z'
draft: false
title: 'Newsletter 2026-12-22'
toc: false
tags: [newsletter articles blogs]
---

Another Week, another round. 

---

Justin Mahon from TrustedSec provides a Windows Hello for Business (WHfB) primer and shows what an attack on an Entra joined device can look like. At the same time, the latest attacker tool, HelloThief, is introduced.
- https://trustedsec.com/blog/hello-and-goodbye-extracting-whfb-keys-and-pins

---
Palo Alto's Unit42 is tracking an emerging threat actor known as Booba Project, Booba Team, or simply Booba. Kathi Whitbey wrote up their approach and presented what sets them apart. There isn't much on the group in terms of MITRE yet, but they seem to focus on double extortion in the medical and public sectors.
- https://unit42.paloaltonetworks.com/booba-project-extortion/

---
Google has introduced a new verification framework. The goal is to prove the correctness of programs at the assembly level. Based on their own initial results, it works well. In general, though, the article also raises the question of how trustworthy gigantic AI-driven proofs are, when a) they are so complex that humans practically cannot check them and b) we cannot be certain that the code and other components always do exactly the right thing.
- https://bughunters.google.com/blog/formal-verification-in-the-age-of-llms

---
Himanshu Anand looked at the new Basic Processes in a Windows 11 Insider Preview. They get by with just 29 syscalls and cannot open files by path or start processes themselves. A privileged parent process hands them the necessary handles, and despite extensive fuzzing in a Hyper-V VM with VBS, he observed no escape. He still doesn't consider it a security boundary.
- https://blog.himanshuanand.com/2026/12/windows-basic-process-trustedapp/

---
Island found two malicious PyPI packages posing as the Anthropic SDK. They also found another package version on separate infrastructure that exfiltrates credentials already during the build process and then waits a bit before continuing with the build and installation. So the actual aggressive behavior happens before the package is even installed.
- https://www.island.io/blog/beyond-pypi-uncovering-new-malware-behind-a-fake-anthropic-sdk

---
Remi Gascou from SpecterOps developed a library for Go that, similar to impacket, gives control over protocols so you can decide for yourself which artifacts end up on the target system. At the time of the article, the library supports SMB1-3, LDAP, Kerberos, DCE/RPC, and access to an IBM i client.
- https://specterops.io/blog/2026/12/17/introducing-manticore-a-go-library-for-building-security-tools/

---
Elastic Security Labs' Daniel Stepanic took a detailed look at the Rust backdoor SUOMIRAT. It is delivered via ClickFix and has by now shown up several times in various stages. The technical analysis is quite interesting to read.
- https://www.elastic.co/security-labs/threat-command/suomirat-rust-backdoor-clickfix-kongtuke

---
Berend Watches describes in his LinkedIn/Medium article something I increasingly see in the OSINT world. Things are brought to light that the publishing person considers true, without regard for personal rights or any verification of whether the analysis is correct, for example by asking follow-up questions. It feels like many people want to show how good their OSINT skills are, especially on social networks like LinkedIn, but then forget professional standards when publishing their results.
- https://medium.com/@BerendWatchusIndependent/when-osint-becomes-investigative-journalism-99e43aeb3aa7

---
Another interesting local privilege escalation on Linux. Juan Agustin Niccolini explains in his article how the bug, which has been in the kernel since 2018, can be exploited via kTLS. (Thanks @4elta for the article)
- https://agus.red/DirtyWrap

---
Eugene Lim aka Spaceraccoon took a look at the data transmission of a modern keyboard. When various problems come together, such as the use of VIA, as with wired peripherals, the risks add up.
- https://spaceraccoon.dev/from-rgb-to-rce-wireless-keyboard/

---

Read you next week.
