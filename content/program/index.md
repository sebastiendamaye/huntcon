---
title: "HUNTCON 2027 Program"
description: "Two-day schedule, speakers, and round table topics for HUNTCON 2027"
layout: "simple"
aliases:
  - /speakers/
---

HUNTCON 2027 runs over two days, **4–5 March 2027**, mixing conference talks and round tables on both days. Attendance is free, but [registration](/registration/) is mandatory for all participants.

- **Talks** come in two formats: a 30-minute slot (including 5 minutes for Q&A) or a 1-hour slot (including 10 minutes for Q&A). Presentation slides will be published on the website after the event (unless the speaker explicitly requests otherwise).
- **Round tables** are 40-minute slots, including a few minutes for panelists to get on stage. Each one is led by an animator with prepared questions, with 5 participants selected from the registrants. All round tables are held under the [**Chatham House Rule**](https://www.chathamhouse.org/about-us/chatham-house-rule): participants are free to use the information shared, but may not reveal the identity or affiliation of any speaker or participant. An anonymized summary of each round table will be published on the website after the event.

Food (buffet) and coffee breaks will be provided throughout the event.

---

## Schedule

### Day 1 — Thursday 4 March

| Time | Session |
|------|---------|
| 08:15 - 08:45 | 🪪 Doors Open & Registration |
| 08:45 - 09:20 | 🚀 Kickoff & Opening Keynote |
| 09:20 - 10:20 | 🎤 [Nobody Changes the Defaults: Hunting Offensive Tooling by Its Factory Settings](#talk-hexastrike) — Hexastrike (1 h) |
| 10:20 - 10:50 | 🎤 [Threat Hunting with PEAK M-ATH: Detecting Malicious Punycode-Encoded Internal Domain Names](#talk-sanofi) — Sanofi (30 min) |
| 10:50 - 11:20 | ☕ Coffee Break |
| 11:20 - 12:20 | 🎤 [PHP2Shell: A Threat Hunter’s Blueprint for Navigating the Chaos](#talk-akamai) — Akamai (1 h) |
| 12:20 - 13:00 | 💬 [Round Table #1 – Threat Hunting Frameworks & Maturity Models](#roundtable-1) |
| 13:00 - 14:45 | 🍴 Lunch & [Exhibitor Hall](/exhibitors/) |
| 14:45 - 15:45 | 🎤 [The AI Hunting Factory](#talk-equans) — Equans (1 h) |
| 15:45 - 16:15 | 🎤 [Who Authorized This Tool Call?](#talk-metanext) — Metanext (30 min) |
| 16:15 - 16:45 | ☕ Coffee Break |
| 16:45 - 17:25 | 💬 [Round Table #2 – AI & Agentic Threat Hunting](#roundtable-2) |
| 17:25 - 18:30 | 🥂 Networking |

### Day 2 — Friday 5 March

| Time | Session |
|------|---------|
| 08:15 - 08:45 | 🪪 Doors Open & Registration |
| 08:45 - 09:00 | 🌅 Day 2 Opening |
| 09:00 - 10:00 | 🎤 [Mozilla/5.0 (Compatible; TotallyLegit): Turning User Agents into a Hunting Opportunity in Cloud Attacks](#talk-proofpoint) — Proofpoint (1 h) |
| 10:00 - 10:30 | 🎤 [Threat Hunting Leveraging macOS Endpoint Security](#talk-jamf) — Jamf (30 min) |
| 10:30 - 11:00 | ☕ Coffee Break |
| 11:00 - 11:40 | 💬 [Round Table #3 – Telemetry Strategy & Data Quality](#roundtable-3) |
| 11:40 - 12:10 | 🎤 [No Macros Needed: Hunting Office Attacks from Commodity Loaders to APT28](#talk-trellix) — Trellix (30 min) |
| 12:10 - 12:40 | 🎤 [Most Hunts Shouldn’t Become Detections: The GATES Method, Tested on 350 Real Rules](#talk-nebulock) — Nebulock (30 min) |
| 12:40 - 13:25 | 🍴 Lunch |
| 13:25 - 14:25 | 🎤 [When node.exe Is Everywhere: From EDR Noise to Model-Assisted Threat Hunting](#talk-schneider-electric) — Schneider Electric (1 h) |
| 14:25 - 15:05 | 💬 [Round Table #4 – Measuring Threat Hunting Value](#roundtable-4) |
| 15:05 - 15:35 | ☕ Coffee Break |
| 15:35 - 16:05 | 🎤 [Hunting at Machine Speed, with Humans on the Loop](#talk-elastic) — Elastic (30 min) |
| 16:05 - 16:45 | 💬 [Round Table #5 – Building and Scaling a Hunting Team](#roundtable-5) |
| 16:45 - 17:15 | Closing Remarks |

*🎤 Talk · 💬 Round table. Click a session title for its abstract or discussion topics. Exact timings may still be adjusted.*

---

## Talks & Speakers

### Day 1 — Thursday 4 March

<div class="talk-card">

#### Nobody Changes the Defaults: Hunting Offensive Tooling by Its Factory Settings {#talk-hexastrike}

*09:20–10:20 · 1-hour talk*

<div class="not-prose" style="display:flex; flex-wrap:wrap; gap:1.5rem; align-items:center; margin:0.75rem 0;">
<a href="https://www.linkedin.com/in/mauricefielenbach/" target="_blank" rel="noopener noreferrer" style="display:flex; align-items:center; gap:0.75rem; text-decoration:none;"><img src="/images/speakers/maurice-fielenbach.webp" alt="Maurice Fielenbach" width="72" height="72" loading="lazy" class="nozoom" style="width:72px; height:72px; border-radius:9999px; object-fit:cover; margin:0;"><span style="display:flex; flex-direction:column; line-height:1.3;"><span style="font-weight:600;">Maurice Fielenbach</span><span style="font-size:0.875rem; opacity:0.75;">Hexastrike</span></span></a>
</div>

<details>
<summary>Abstract</summary>

Offensive frameworks and penetration testing tools ship with default configurations. The operators who use them, from red teams to ransomware affiliates, frequently leave those defaults untouched. Each default leaves a consistent trace in authentication records, process and service telemetry, named objects and network traffic. Those traces keep working long after file hashes and infrastructure have rotated.

Drawing on recent incident response engagements, this talk shows how the default settings of widely used offensive tools exposed intrusions that signature-based controls missed. We present a structured approach for cataloging tool defaults, mapping them to the telemetry that records them, and turning them into high-confidence, low-cost hunts. We also examine the false-positive landscape, how durable each signal is once an operator customizes the tool, and how to keep these hunts current as tooling evolves.

Attendees will leave with a practical method for detecting adversaries who rely on tools they never fully configured.

</details>

</div>

<div class="talk-card">

#### Threat Hunting with PEAK M-ATH: Detecting Malicious Punycode-Encoded Internal Domain Names {#talk-sanofi}

*10:20–10:50 · 30-minute talk*

<div class="not-prose" style="display:flex; flex-wrap:wrap; gap:1.5rem; align-items:center; margin:0.75rem 0;">
<a href="https://www.linkedin.com/in/jeanmarcalbert/" target="_blank" rel="noopener noreferrer" style="display:flex; align-items:center; gap:0.75rem; text-decoration:none;"><img src="/images/speakers/jean-marc-albert.webp" alt="Jean-Marc Albert" width="72" height="72" loading="lazy" class="nozoom" style="width:72px; height:72px; border-radius:9999px; object-fit:cover; margin:0;"><span style="display:flex; flex-direction:column; line-height:1.3;"><span style="font-weight:600;">Jean-Marc Albert</span><span style="font-size:0.875rem; opacity:0.75;">Sanofi</span></span></a>
</div>

<details>
<summary>Abstract</summary>

Internationalized Domain Names and Punycode (RFC 3492 for accents and non-latin alphabets) allow non-ASCII characters to work in domain names across the web, but attackers frequently abuse them for homograph phishing and infrastructure deception. In raw DNS logs, the xn-- prefix provides a clear collection anchor. The challenge is volume: benign IDNs from international brands, CDNs, and localized services create massive background noise, making naive string-match alerts unmanageable.

This talk presents an operational hunt built on the PEAK framework's Model-Assisted Threat Hunting (M-ATH) sub-process. It shows how combining algorithmic scoring with analyst review turns noisy, high-volume DNS telemetry into prioritized, explainable leads.

What will be covered:

- Ingesting DNS logs from EDR and SIEM platforms, decoding Punycode, and running Unicode TR39 confusable, skeleton, and IDNA/UTS#46 checks.
- Combining six independent signal families into an explainable score: lexical heuristics, Unicode deception, threat intelligence and registrar data, query prevalence, passive DNS infrastructure, and pre-computed brand homographs.
- The operational feedback loop: turning reviewed false positives into suppression lists and using confirmed malicious hits to refine detection rules, cutting hunt noise.
- Supply-side risk: why hundreds of convincing brand homographs remain unregistered, and how defenders can generate and track these domains proactively.

Attendees will leave with working queries, scoring logic, and practical steps to deploy this hunt in their own networks.

</details>

</div>

<div class="talk-card">

#### PHP2Shell: A Threat Hunter’s Blueprint for Navigating the Chaos {#talk-akamai}

*11:20–12:20 · 1-hour talk*

<div class="not-prose" style="display:flex; flex-wrap:wrap; gap:1.5rem; align-items:center; margin:0.75rem 0;">
<a href="https://www.linkedin.com/in/abdeslam-bella-25b9ab101/" target="_blank" rel="noopener noreferrer" style="display:flex; align-items:center; gap:0.75rem; text-decoration:none;"><img src="/images/speakers/abdeslam-bella.webp" alt="Abdeslam Bella" width="72" height="72" loading="lazy" class="nozoom" style="width:72px; height:72px; border-radius:9999px; object-fit:cover; margin:0;"><span style="display:flex; flex-direction:column; line-height:1.3;"><span style="font-weight:600;">Abdeslam Bella</span><span style="font-size:0.875rem; opacity:0.75;">Akamai</span></span></a>
</div>

<details>
<summary>Abstract</summary>

A critical CVE drops, an emergency signature is pushed to production, and dashboards show blocks. Mission accomplished? Not even close. Adversaries rapidly adapt—mutating payloads, altering encodings, and changing delivery headers to evade day-one signatures. Defenders are left with a critical question: when a rule fires, what attacks are slipping through right behind it?

Using the PHP Core vulnerabilities (CVE-2026-109618 and CVE-2026-109619, known as PHP2Shell) as a real-world case study, this session details a repeatable, hypothesis-driven threat hunting methodology that combines public exploit intelligence with live traffic analysis. We demonstrate how to take early, unstructured threat intelligence, formulate testable hunting hypotheses, proactively query telemetry streams, and systematically uncover active exploitation and stealthy bypass variants.

We also examine a critical attribution trap: even a malicious payload in PHP_SESSION_UPLOAD_PROGRESS may target an older, unrelated exploit chain. Our retrospective review of saved WAF telemetry found similar attacks dating back to September 2026 that appeared consistent with older session-upload-progress and local-file-inclusion techniques. Hunters must validate the specific CVE mechanism before counting that traffic as exploitation of the new vulnerability.

First, we will explore how to effectively scout open-source repositories and advisories to translate fragmented vulnerability intelligence into targeted hunting queries. Next, we will share techniques on how to pivot from a suspicious request to inspecting follow-up traffic from the same actor, and how it helped us reveal the attacker’s subsequent mutation attempts and uncover variants. We also detail how to safely feed hunting findings back into detection and evaluate accuracy before enabling active blocking. Finally, we will show how we at Akamai built an autonomous intelligence pipeline utilizing a multi-agent system to hunt, triage, analyze code, verify exploits, and suggest mitigations—scaling and accelerating this entire process to drastically reduce our response timeline. Attendees will leave with an actionable, vendor-agnostic hunting blueprint and triage workflow to transform emerging PoC chatter and chaotic telemetry into resilient detection loops and proactive threat hunts.

</details>

</div>

<div class="talk-card">

#### The AI Hunting Factory {#talk-equans}

*14:45–15:45 · 1-hour talk*

<div class="not-prose" style="display:flex; flex-wrap:wrap; gap:1.5rem; align-items:center; margin:0.75rem 0;">
<a href="https://www.linkedin.com/in/maximelarrieu/" target="_blank" rel="noopener noreferrer" style="display:flex; align-items:center; gap:0.75rem; text-decoration:none;"><img src="/images/speakers/maxime-larrieu.webp" alt="Maxime Larrieu" width="72" height="72" loading="lazy" class="nozoom" style="width:72px; height:72px; border-radius:9999px; object-fit:cover; margin:0;"><span style="display:flex; flex-direction:column; line-height:1.3;"><span style="font-weight:600;">Maxime Larrieu</span><span style="font-size:0.875rem; opacity:0.75;">Equans</span></span></a>
<a href="https://www.linkedin.com/in/stanislas-m/" target="_blank" rel="noopener noreferrer" style="display:flex; align-items:center; gap:0.75rem; text-decoration:none;"><img src="/images/speakers/placeholder.svg" alt="Stanislas Medrano" width="72" height="72" loading="lazy" class="nozoom" style="width:72px; height:72px; border-radius:9999px; object-fit:cover; margin:0;"><span style="display:flex; flex-direction:column; line-height:1.3;"><span style="font-weight:600;">Stanislas Medrano</span><span style="font-size:0.875rem; opacity:0.75;">Equans</span></span></a>
</div>

<details>
<summary>Abstract</summary>

Discover how Equans is making threat hunting more scalable and repeatable with AI without taking analysts out of the loop. Grounded in the PEAK methodology, our approach turns threat exploration into clear hypotheses and query-ready workflows, with human validation and security built in at every step. Join us to see how thoughtful automation can help teams hunt smarter, faster and with confidence.

</details>

</div>

<div class="talk-card">

#### Who Authorized This Tool Call? {#talk-metanext}

*15:45–16:15 · 30-minute talk*

<div class="not-prose" style="display:flex; flex-wrap:wrap; gap:1.5rem; align-items:center; margin:0.75rem 0;">
<a href="https://www.linkedin.com/in/badre-bousalem/" target="_blank" rel="noopener noreferrer" style="display:flex; align-items:center; gap:0.75rem; text-decoration:none;"><img src="/images/speakers/badre-bousalem.webp" alt="Badre Bousalem" width="72" height="72" loading="lazy" class="nozoom" style="width:72px; height:72px; border-radius:9999px; object-fit:cover; margin:0;"><span style="display:flex; flex-direction:column; line-height:1.3;"><span style="font-weight:600;">Badre Bousalem</span><span style="font-size:0.875rem; opacity:0.75;">Metanext</span></span></a>
</div>

<details>
<summary>Abstract</summary>

This talk explores how threat hunters can identify unauthorized actions across AI agent handoffs and Model Context Protocol (MCP) tool calls. Using a practical replay environment, it shows how correlating delegation, tool integrity, data access, and transfer records can uncover actions that appear legitimate when viewed in isolation. Attendees will leave with concrete hunting methods and an understanding of the telemetry needed to investigate agentic AI environments.

</details>

</div>

### Day 2 — Friday 5 March

<div class="talk-card">

#### Mozilla/5.0 (Compatible; TotallyLegit): Turning User Agents into a Hunting Opportunity in Cloud Attacks {#talk-proofpoint}

*09:00–10:00 · 1-hour talk*

<div class="not-prose" style="display:flex; flex-wrap:wrap; gap:1.5rem; align-items:center; margin:0.75rem 0;">
<a href="https://www.linkedin.com/in/rachel-r-6426b917a/" target="_blank" rel="noopener noreferrer" style="display:flex; align-items:center; gap:0.75rem; text-decoration:none;"><img src="/images/speakers/rachel-rabin.webp" alt="Rachel Rabin" width="72" height="72" loading="lazy" class="nozoom" style="width:72px; height:72px; border-radius:9999px; object-fit:cover; margin:0;"><span style="display:flex; flex-direction:column; line-height:1.3;"><span style="font-weight:600;">Rachel Rabin</span><span style="font-size:0.875rem; opacity:0.75;">Proofpoint</span></span></a>
<a href="https://www.linkedin.com/in/dario-nisi/" target="_blank" rel="noopener noreferrer" style="display:flex; align-items:center; gap:0.75rem; text-decoration:none;"><img src="/images/speakers/dario-nisi.webp" alt="Dario Nisi" width="72" height="72" loading="lazy" class="nozoom" style="width:72px; height:72px; border-radius:9999px; object-fit:cover; margin:0;"><span style="display:flex; flex-direction:column; line-height:1.3;"><span style="font-weight:600;">Dario Nisi</span><span style="font-size:0.875rem; opacity:0.75;">Proofpoint</span></span></a>
</div>

<details>
<summary>Abstract</summary>

Attackers spoof User Agent (UA) strings to blend in, but their choices often make them stand out.

User Agent strings are among the most widely collected artifacts in cloud authentication telemetry, yet they remain underutilized by threat hunters.

Drawing on large-scale Microsoft 365 and Entra ID telemetry, this talk examines how UA tradecraft is implemented across modern cloud intrusions, including password spraying and phishing-as-a-service operations. We explore why attackers manipulate UAs, from bypassing Conditional Access policies and downgrading authentication flows to evading detections and obscuring the identity of the underlying tooling.

The talk introduces a simple framework for evaluating indicators across two dimensions: fidelity (how strongly an indicator suggests malicious activity) and recurrence (how likely it is to reappear across intrusions). Through real-world case studies, including hardcoded defaults that outlive their tools, flawed rotation schemes, large-scale randomization campaigns, and phishing kits whose architecture determines whether UA artefacts survive at all, we show that the most valuable detection opportunities come from the mistakes, constraints, and design decisions embedded within attacker tooling.

Attendees will leave with a practical framework for turning User Agent data into hunting opportunities.

</details>

</div>

<div class="talk-card">

#### Threat Hunting Leveraging macOS Endpoint Security {#talk-jamf}

*10:00–10:30 · 30-minute talk*

<div class="not-prose" style="display:flex; flex-wrap:wrap; gap:1.5rem; align-items:center; margin:0.75rem 0;">
<a href="https://www.linkedin.com/in/thspclb/" target="_blank" rel="noopener noreferrer" style="display:flex; align-items:center; gap:0.75rem; text-decoration:none;"><img src="/images/speakers/matteo-bolognini.webp" alt="Matteo Bolognini" width="72" height="72" loading="lazy" class="nozoom" style="width:72px; height:72px; border-radius:9999px; object-fit:cover; margin:0;"><span style="display:flex; flex-direction:column; line-height:1.3;"><span style="font-weight:600;">Matteo Bolognini</span><span style="font-size:0.875rem; opacity:0.75;">Jamf</span></span></a>
<a href="https://www.linkedin.com/in/thijs-xhaflaire-290b63a5/" target="_blank" rel="noopener noreferrer" style="display:flex; align-items:center; gap:0.75rem; text-decoration:none;"><img src="/images/speakers/thijs-xhaflaire.webp" alt="Thijs Xhaflaire" width="72" height="72" loading="lazy" class="nozoom" style="width:72px; height:72px; border-radius:9999px; object-fit:cover; margin:0;"><span style="display:flex; flex-direction:column; line-height:1.3;"><span style="font-weight:600;">Thijs Xhaflaire</span><span style="font-size:0.875rem; opacity:0.75;">Jamf</span></span></a>
</div>

<details>
<summary>Abstract</summary>

Most macOS hunting still starts from alerts. This talk starts from the stream. Apple's Endpoint Security (ES) API records what actually happens on a Mac, in order: process, file and extended attribute activity, with code signing and process lineage attached to every event. We will take a look at eslogger, built into macOS, and the open-source Mac Monitor app which provide a conventient UI to dig into the ES events.

We open with a real macOS infostealer infection captured with eslogger and replayed as a process tree in es.decompiler.dev, then work backwards: how ES differs from snapshot-style telemetry such as osquery, how to read a single event, and how to follow lineage without falling for false trails, including why curl | bash never appears in curl's arguments.

We then walk the stealer chain stage by stage, from a pasted curl one-liner to exfiltration, and turn each stage into a hunt hypothesis and a portable Sigma rule. We close with what it takes to stream the same telemetry from a fleet into any SIEM, without tying you to a vendor.

Attendees leave with a repeatable workflow: capture, visualize, hypothesize, codify.

</details>

</div>

<div class="talk-card">

#### No Macros Needed: Hunting Office Attacks from Commodity Loaders to APT28 {#talk-trellix}

*11:40–12:10 · 30-minute talk*

<div class="not-prose" style="display:flex; flex-wrap:wrap; gap:1.5rem; align-items:center; margin:0.75rem 0;">
<a href="https://www.linkedin.com/in/phd-phuc/" target="_blank" rel="noopener noreferrer" style="display:flex; align-items:center; gap:0.75rem; text-decoration:none;"><img src="/images/speakers/duy-phuc-pham.webp" alt="Duy Phuc Pham" width="72" height="72" loading="lazy" class="nozoom" style="width:72px; height:72px; border-radius:9999px; object-fit:cover; margin:0;"><span style="display:flex; flex-direction:column; line-height:1.3;"><span style="font-weight:600;">Duy Phuc Pham</span><span style="font-size:0.875rem; opacity:0.75;">Trellix</span></span></a>
</div>

<details>
<summary>Abstract</summary>

In 2022 Microsoft blocked macros in files from the internet, and the malicious Office document was declared dead. It wasn't. Commodity crews moved to ISO, LNK and OneNote files. APT groups moved to document features that never needed a macro: remote templates, OLE objects, Follina and Office security bypasses.

This talk follows that shift from a hunter's point of view and ends with APT28. In January 2026, one day after Microsoft patched an Office bypass, the group sent weaponized documents from compromised government mailboxes to defense and transport targets in nine countries. Opening the file was enough, with no macro prompt. Our first detection came from a generic RTF/OLE rule written for possible exploits. We then used LLM agents connected to our own email, endpoint and sandbox data to scope the campaign, and we'll show where those agents went wrong.

You'll leave with hunt ideas that catch Office document attacks with or without macros.

</details>

</div>

<div class="talk-card">

#### Most Hunts Shouldn’t Become Detections: The GATES Method, Tested on 350 Real Rules {#talk-nebulock}

*12:10–12:40 · 30-minute talk*

<div class="not-prose" style="display:flex; flex-wrap:wrap; gap:1.5rem; align-items:center; margin:0.75rem 0;">
<a href="https://www.linkedin.com/in/sydneymarrone/" target="_blank" rel="noopener noreferrer" style="display:flex; align-items:center; gap:0.75rem; text-decoration:none;"><img src="/images/speakers/sydney-marrone.webp" alt="Sydney Marrone" width="72" height="72" loading="lazy" class="nozoom" style="width:72px; height:72px; border-radius:9999px; object-fit:cover; margin:0;"><span style="display:flex; flex-direction:column; line-height:1.3;"><span style="font-weight:600;">Sydney Marrone</span><span style="font-size:0.875rem; opacity:0.75;">Nebulock</span></span></a>
</div>

<details>
<summary>Abstract</summary>

Not every successful threat hunt should become a detection. So why do we keep treating detection creation as the default outcome?

GATES is a five-question framework designed to help practitioners make that decision consistently. Is the behavior Generalizable, Additive to existing coverage, Tunable against normal activity, Exposure-tested against evasion, and Sustainable to maintain?

But we didn't want to build another framework that just sounds good on paper.

We tested GATES against 350 real detection patterns across production rules, community Sigma rules, model-assisted hunts, and behavioral baselines. Only 18% passed cleanly. Another 42% were better suited for recurring hunts rather than standing detections.

In this talk, we'll break down the five gates, share what we learned, and walk through real examples of what should become a detection, what needs more work, and what should stay a hunt. We'll also show how GATES connects ATHF and ADEF to help practitioners make better, more defensible decisions about what happens after a hunt.

</details>

</div>

<div class="talk-card">

#### When node.exe Is Everywhere: From EDR Noise to Model-Assisted Threat Hunting {#talk-schneider-electric}

*13:25–14:25 · 1-hour talk*

<div class="not-prose" style="display:flex; flex-wrap:wrap; gap:1.5rem; align-items:center; margin:0.75rem 0;">
<a href="https://www.linkedin.com/in/sebastiendamaye/" target="_blank" rel="noopener noreferrer" style="display:flex; align-items:center; gap:0.75rem; text-decoration:none;"><img src="/images/speakers/sebastien-damaye.webp" alt="Sebastien Damaye" width="72" height="72" loading="lazy" class="nozoom" style="width:72px; height:72px; border-radius:9999px; object-fit:cover; margin:0;"><span style="display:flex; flex-direction:column; line-height:1.3;"><span style="font-weight:600;">Sebastien Damaye</span><span style="font-size:0.875rem; opacity:0.75;">Schneider Electric</span></span></a>
<a href="https://www.linkedin.com/in/harish-tiwari-160a7bbb/" target="_blank" rel="noopener noreferrer" style="display:flex; align-items:center; gap:0.75rem; text-decoration:none;"><img src="/images/speakers/harish-tiwari.webp" alt="Harish Tiwari" width="72" height="72" loading="lazy" class="nozoom" style="width:72px; height:72px; border-radius:9999px; object-fit:cover; margin:0;"><span style="display:flex; flex-direction:column; line-height:1.3;"><span style="font-weight:600;">Harish Tiwari</span><span style="font-size:0.875rem; opacity:0.75;">Schneider Electric</span></span></a>
</div>

<details>
<summary>Abstract</summary>

Node.js is no longer limited to developer workstations. The runtime is embedded in enterprise software, automation tools, CI/CD infrastructure and commercial applications, making node.exe both widespread and difficult to investigate at scale. The same capabilities that make Node.js useful to legitimate applications also make it attractive to attackers, who can deploy the runtime alongside malicious JavaScript to establish persistence, communicate remotely, execute tasks or perform follow-on activity.

This talk presents a practical threat-hunting journey that began with a simple SentinelOne query returning approximately 13,000 endpoints in only four hours. Rather than treating node.exe as inherently suspicious, the investigation uses the PEAK methodology to establish a baseline, identify legitimate execution patterns and formulate a behavior-focused hypothesis around unusual ancestry, child processes, network connections and persistence activity.

The session then examines how execution paths, command lines, publishers, process trees and endpoint prevalence can reduce the investigation population without relying on fragile allowlists. It also explores the point at which conventional query refinement stops scaling and model-assisted threat hunting becomes valuable. Isolation Forest and k-nearest neighbors are used to prioritize unusual combinations for analyst review, not to automatically label anomalies as malicious.

Attendees will leave with a reusable methodology for investigating legitimate dual-use runtimes, moving from broad EDR telemetry to explainable findings, and deciding whether the result should become a reusable hunt query, enrichment, automated detection or documented telemetry gap.

</details>

</div>

<div class="talk-card">

#### Hunting at Machine Speed, with Humans on the Loop {#talk-elastic}

*15:35–16:05 · 30-minute talk*

<div class="not-prose" style="display:flex; flex-wrap:wrap; gap:1.5rem; align-items:center; margin:0.75rem 0;">
<a href="https://www.linkedin.com/in/yannick-fhima-phd-b16455/" target="_blank" rel="noopener noreferrer" style="display:flex; align-items:center; gap:0.75rem; text-decoration:none;"><img src="/images/speakers/yannick-fhima.webp" alt="Yannick Fhima" width="72" height="72" loading="lazy" class="nozoom" style="width:72px; height:72px; border-radius:9999px; object-fit:cover; margin:0;"><span style="display:flex; flex-direction:column; line-height:1.3;"><span style="font-weight:600;">Yannick Fhima</span><span style="font-size:0.875rem; opacity:0.75;">Elastic</span></span></a>
<a href="https://www.linkedin.com/in/alexandre-zaratin/" target="_blank" rel="noopener noreferrer" style="display:flex; align-items:center; gap:0.75rem; text-decoration:none;"><img src="/images/speakers/alexandre-zaratin.webp" alt="Alexandre Zaratin" width="72" height="72" loading="lazy" class="nozoom" style="width:72px; height:72px; border-radius:9999px; object-fit:cover; margin:0;"><span style="display:flex; flex-direction:column; line-height:1.3;"><span style="font-weight:600;">Alexandre Zaratin</span><span style="font-size:0.875rem; opacity:0.75;">Elastic</span></span></a>
</div>

<details>
<summary>Abstract</summary>

Attackers now turn a published threat report into working tradecraft faster than most teams can turn it into coverage. Hunting by hand cannot close that gap, and neither can an LLM wired to every alert, as Elastic’s own security team learned when AI costs jumped by $20k in a month.

This talk shows how Elastic runs continuous threat hunting in its own environment (“Customer Zero”) with AlertZero’s Hunting worker, built on Elastic Agent Builder. The worker reads unstructured threat research, extracts the behaviors, and writes schema-aware ES|QL that is dry-run against real index mappings. It sweeps telemetry across endpoint, cloud, and identity, and raises a finding only on a real hit. Every finding carries its query, evidence, and provenance, and every proposed rule is deployed disabled for an analyst to approve.

We also show where automation shortens MTTD (intel to coverage, hit to campaign) and MTTR (finding to decision), the guardrails that keep humans in control, and the cost lessons learned from running agents in production.

</details>

</div>

---

## Round Table Topics

During [registration](/registration/), select the round tables you'd like to contribute to. For each topic, 5 candidates will be chosen from the registrants to go on stage and share their experience and insights with the audience.

### 1. Threat Hunting Frameworks & Maturity Models {#roundtable-1}

*"How do we organize, measure, and scale threat hunting?"*

Discussion points:
- Framework adoption (PEAK, Sqrrl, TaHiTI, custom)
- Maturity assessment & benchmarking
- Operating models & team structure
- Success metrics & KPIs
- Future framework evolution

### 2. AI & Agentic Threat Hunting {#roundtable-2}

*"How are AI systems changing the threat hunting workflow?"*

Discussion points:
- Current AI use cases
- Vibe hunting
- Human vs agent responsibilities
- Trust, validation & oversight
- Adoption challenges & risks
- The future threat hunter

### 3. Telemetry Strategy & Data Quality {#roundtable-3}

*"Are we hunting with the right data?"*

Discussion points:
- EDR vs NDR vs SIEM
- DNS visibility
- Identity telemetry
- Data quality
- Cost vs visibility

### 4. Measuring Threat Hunting Value {#roundtable-4}

*"How do we prove hunting is worth the investment?"*

Discussion points:
- KPIs / metrics
- Detections generated
- Incidents prevented
- Executive reporting
- ROI

### 5. Building and Scaling a Hunting Team {#roundtable-5}

*"People, skills, operating models, and culture."*

Discussion points:
- Dedicated hunters vs rotating analysts
- Skill development
- Red/Purple/Hunt collaboration
- Threat hunting career paths
- Offshore/onshore models
