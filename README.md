# Day 03 — Phishing Analysis & Social Engineering Defense

## 📌 Overview & Scenario
Attackers targeted the residents of Wareville with a deceptive email promising a fully paid December off, exploiting psychological triggers rather than technical software vulnerabilities. Stepping into McSkidy's role, the objective of this challenge is to dissect social engineering persuasion levers, apply a structured five-point email triage methodology, and classify legitimate versus malicious emails inside a live Wareville inbox simulation.

## 🛠️ Tools & Concepts Used
* **Tools:** Wareville Webmail Client (Sender Header Expansion & Link Preview Inspection)
* **Concepts:** Social Engineering, Persuasion Levers (Authority, Reward/Greed, Urgency), Typosquatting & Homoglyph Lookalike Domains, Masked/Shortened URLs, Out-of-Band Verification (Second Channel)
* **Core Verification Workflow:** `Verify the Source` $\rightarrow$ `Verify the Destination` $\rightarrow$ `Verify the Request`

---

## 🔍 Investigation & Walkthrough

### 1. Psychological Levers in Social Engineering
Phishing targets human decision-making rather than technical firewalls or code. The Wareville campaign combined three classic psychological triggers to bypass critical thinking:
* **Authority:** Impersonating a trusted internal entity (`Wareville Townhall` / employer) to induce compliance.
* **Tempting Offer (Reward):** Offering a generous, unexpected benefit (*a fully paid December off*) to lower skepticism.
* **Urgency:** Creating artificial time pressure (*"act before the offer disappears"*) to rush the victim into clicking before verifying.

### 2. The Five-Point Phishing Triage Framework
Because AI tools now enable attackers to generate flawless grammar and personalized phrasing, email triage relies on five technical and behavioral indicators:
1. **Display Name vs. True Sender Address:** Expanding the sender header to verify that the underlying email address matches the claimed organization.
2. **Lookalike Domains (Typosquatting / Homoglyphs):** Inspecting domains for subtle character substitutions or additions (e.g., swapping lowercase `l` for uppercase `I` in `@wareviIle.thm`, or adding hyphens such as `wareville-hr.thm`).
3. **Masked & Shortened Links:** Hovering over hyperlinks on desktop (or long-pressing on mobile) to inspect the actual destination URL before clicking, watching out for unexpected redirects or URL shorteners (`bit.ly`).
4. **Artificial Urgency & Pressure:** Treating high-pressure deadlines or account suspension threats as triggers to slow down rather than act impulsively.
5. **Generic Greetings:** Identifying mass-distributed templates (`"Dear Customer"`) versus context-aware internal communication.

### 3. Live Inbox Triage Methodology (How I Solved It)
To clear the inbox classification challenge and retrieve the final flag, I evaluated each incoming message systematically against common phishing mistakes rather than relying on surface-level appearance:
* **Sender & Domain Verification:** Expanded the sender details on every email to verify whether the actual domain matched official organizational domains (`@wareville.thm` / `@tbfc.thm`), watching closely for external addresses hidden behind trusted display names and subtle typosquatting/homoglyph swaps.
* **Link Destination Inspection:** Hovered over every call-to-action button and hyperlink to confirm the destination URL matched the expected internal service, flagging mismatched domains or suspicious redirects.
* **Context & Tone Analysis:** Evaluated whether the greeting was personalized or generic (`"Dear Customer"`), and treated high-pressure deadlines, account suspension warnings, or unsolicited rewards as red flags requiring out-of-band verification.
* **Legitimate Baseline Filtering:** Separated routine, context-consistent operational messages (such as internal meeting reschedules or standard team updates with valid internal domains and no coercive lures) from spoofed alerts.

Applying this checklist consistently across the inbox allowed me to reach the pass threshold and obtain the flag: `THM{wareville_mcskidy_last_line_of_defense}`.

---

## ✅ Challenge Answers

| Question | Answer |
| :--- | :--- |
| Phishing tricks a person into acting rather than breaking into software. What is the general category of attack this makes it? | `social engineering` |
| The Wareville email pushes readers to act before the offer disappears. Which persuasion lever does that time pressure create? | `urgency` |
| The Google and Facebook fraud reached the staff who paid the invoices, never the security teams. Phishing therefore targets ______ rather than machines? | `humans` |
| On a desktop, what action lets you preview a link's true destination without clicking it? | `hover` |
| An email's display name reads TBFC HR, but the real address ends in @wareviIle.thm with a capital I (I) where the lowercase l (l) should be used instead. What kind of deceptive domain is this? | `lookalike domain` |
| You get an unexpected, urgent request that claims to be from your employer. Before acting, you should confirm it through a separate, known-good route. What is this route called? | `second channel` |
| What is the flag the Wareville inbox reveals once you clear the pass threshold? | `THM{wareville_mcskidy_last_line_of_defense}` |

---

## 🛡️ Mitigation & Defensive Takeaways
* **Out-of-Band Verification (Second Channel):** Never validate an unexpected financial, credential, or urgent executive request using contact details embedded in the suspicious message; confirm through an independent, known-good channel (such as an internal directory phone number or verified corporate chat).
* **Email Authentication Controls:** Enforce **SPF**, **DKIM**, and **DMARC** policies alongside external sender warning banners to block domain spoofing and flag lookalike external messages before they reach end users.
* **URL Inspection & Link Protection:** Train users to preview destination URLs via hover/long-press and deploy secure email gateways (SEGs) with link-rewriting and sandboxing capabilities to neutralize malicious redirects and shortened URLs.