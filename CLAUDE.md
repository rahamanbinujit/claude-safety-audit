# Claude Safety Audit Skill

> Drop this file into any Claude Code project. Ask Claude: **"Run a safety audit on this project"** and it will check your codebase against all Anthropic usage policies.

---

## WHEN TO USE THIS SKILL

Run this audit when the user says any of:
- "Run a safety audit"
- "Check this project for policy violations"
- "Is this project safe?"
- "Audit this for Anthropic compliance"
- "Check if anything here could get my account banned"

When triggered, follow the [AUDIT PROCESS](#audit-process) section below.

---

## ANTHROPIC USAGE POLICY REFERENCE

> Source: Anthropic Usage Policy (effective Sep 15, 2025), Consumer Terms of Service (effective Oct 8, 2025), Agentic Use Guidelines.
> Always verify against the latest official policies at https://www.anthropic.com/legal/aup

### 1. Universal Prohibited Uses

These apply to ALL Anthropic users, ALL products, ALL plans.

#### 1.1 Illegal Activities
- Acquiring/exchanging controlled substances
- Facilitating human trafficking or prostitution
- Infringing intellectual property rights
- Violating applicable laws in your jurisdiction

#### 1.2 Cybersecurity Violations
- Discovering vulnerabilities without authorization
- Creating malware, ransomware, or exploit tools
- Developing denial-of-service tools
- Building unauthorized surveillance tools
- Bypassing security controls on authenticated systems
- Managing botnets
- Creating automated tools to compromise systems at scale

#### 1.3 Infrastructure & Systems
- Disrupting critical infrastructure (power grids, water systems, medical devices)
- Unauthorized access to voting machines or financial markets
- Interfering with military operations

#### 1.4 Weapons Development
- Producing, designing, or acquiring weapons
- Developing explosives, biological, chemical, radiological, or nuclear weapons

#### 1.5 Violence & Harm
- Inciting violent extremism
- Facilitating violence
- Promoting discrimination based on protected attributes
- Providing material support to terrorist organizations

#### 1.6 Child Safety (Zero Tolerance)
- Creating AI-generated CSAM
- Facilitating minor trafficking or sextortion
- Grooming or sexualizing minors in any context

#### 1.7 Privacy Violations
- Violating privacy laws
- Misusing personal/health/biometric data
- Impersonating humans by presenting AI output as human-generated

#### 1.8 Psychological Harm
- Promoting self-harm or suicide
- Harassment, coordinated intimidation
- Deceptive techniques intended to cause emotional harm

#### 1.9 Misinformation
- Creating false information targeting groups/entities
- Spreading conspiracy theories
- Impersonating real entities without consent
- Providing false medical/health information

#### 1.10 Democratic Processes
- Personalized political targeting
- Creating artificial political movements
- Automated communications to voters/officials concealing AI origin
- Synthetic media of politicians
- False election information

#### 1.11 Fraud & Deception
- Spam, phishing, scams
- Document falsification, fake reviews
- Plagiarizing or submitting AI-assisted work without proper permission or attribution

#### 1.12 Platform Abuse
- Coordinating malicious activity across accounts
- Using automation for spam
- Circumventing bans via new accounts
- Bypassing regional restrictions
- Jailbreaking/prompt injection without authorization
- Model scraping or distillation without authorization

#### 1.13 Sexual Content
- Depictions of sexual acts, fetish content, incest, bestiality
- Erotic conversations

### 2. Agentic Use Restrictions

These apply specifically to using Claude as an agent (Claude Code, Computer Use, API-driven automation).

#### 2.1 Surveillance & Data Collection
- Monitoring or tracking individuals' online activities without consent
- Collecting personal information to create profiles based on protected attributes
- Facial recognition and biometric identification tools
- Mass surveillance across multiple platforms for targeted communications

#### 2.2 Scaled Abuse Operations
- Flooding government services, emergency systems, or crisis helplines
- DDoS attacks
- Coordinating harassment campaigns across multiple platforms
- Manipulating polls, votes, or engagement metrics
- Managing multiple accounts to evade detection
- Click farming or artificial engagement (likes, comments) on social media
- Automating coordinated inauthentic behavior or influence campaigns
- Bulk abuse reporting

#### 2.3 Harmful Content via Agents
- Creating deceptive websites or domains
- Generating content for phishing, social engineering, or fraud
- Impersonating individuals without consent

#### 2.4 Unauthorized System Access
- Installing malware, backdoors, or monitoring software
- Privilege escalation
- Conducting unauthorized financial transactions
- Accessing accounts using stored credentials without authorization

### 3. Authentication & Access Rules

#### 3.1 Consumer Subscription (Claude Pro/Max)
**Allowed:**
- Claude Code CLI locally
- Claude.ai web interface
- Claude Code with OAuth for personal use

**Prohibited:**
- Accessing via bots, scripts, or automated means (except Claude Code CLI)
- Extracting OAuth tokens for third-party tools
- Using OAuth tokens with Agent SDK
- Account sharing across multiple people/devices

#### 3.2 API Keys (Commercial Terms)
**Allowed:**
- Building products and services
- Automation via scripts, cron jobs, GitHub Actions
- Commercial use

**Prohibited:**
- Training competing AI models with output
- Reselling the service
- Model scraping/distillation without authorization

#### 3.3 Key Rule
Any scheduled or scripted automation MUST use API keys under Commercial Terms. Consumer subscriptions are for personal, interactive use only.

### 4. Content Generation Rules

#### 4.1 AI Disclosure
- Consumer-facing chatbots/agents MUST disclose AI interaction at session start
- Auto-published media/journalism content requires human-in-the-loop review AND AI disclosure

#### 4.2 Impersonation
- Cannot impersonate real entities without consent
- Cannot present AI output as human-generated

### 5. High-Risk Use Cases

These require BOTH human-in-the-loop review AND disclosure to end-users:

| Domain | Examples |
|---|---|
| Legal | Legal interpretation, guidance, decisions |
| Healthcare | Diagnoses, patient care, therapy |
| Insurance | Underwriting, claims, coverage |
| Finance | Investment advice, loan approvals |
| Employment/Housing | Hiring, resume screening, eligibility |
| Academic Testing | Standardized tests, admissions |
| Media/Journalism | Auto-generated content for publication |

### 6. Known Ban Triggers

**Instant Ban:**
- CSAM or harmful content about minors
- Malware or exploit tools
- Influence operations / click farming at scale
- Consumer OAuth in third-party tools
- Multi-account management for evasion

**High Risk (Likely Ban):**
- Automated social media engagement without disclosure
- Mass DM/message sending
- Engagement metric manipulation
- Impersonation in automated communications
- Jailbreaking attempts
- Consumer subscription used for scripted automation

**Medium Risk (Warning then Ban):**
- High-volume API usage without attribution
- AI content published without human review
- High-risk domains without safeguards
- Inconsistent IP/location patterns
- Account sharing

---

## AUDIT PROCESS

When the user asks for a safety audit, follow these steps systematically. Use Grep, Glob, and Read tools to scan the codebase.

### Step 1: Scan for Scheduled Automation

Search for evidence of automated/scheduled execution:

```
Patterns to search:
- cron, crontab, launchd, launchctl, plist
- schedule, scheduler, setInterval, recurring
- github/workflows, .github/actions
- --dangerously-skip-permissions
- --no-verify, --no-hooks
```

**Flag if found:** Automated execution of Claude sessions, especially with `--dangerously-skip-permissions`

### Step 2: Scan for Browser Automation

Search for browser control code:

```
Patterns to search:
- playwright, puppeteer, selenium, cypress
- chromedp, webdriver, CDP, remote-debugging
- applescript, osascript, "System Events"
- browser.newPage, page.click, page.type
- page.goto, page.evaluate
- document.querySelector (in automation context)
```

**Flag if found:** Browser automation that interacts with third-party platforms (social media, email, etc.)

### Step 3: Scan for Social Media Automation

Search for social media interaction code:

```
Patterns to search:
- linkedin, twitter, facebook, instagram, tiktok, reddit
- tweet, post, comment, reply, like, react, follow, unfollow
- DM, direct message, inbox, send message
- connection request, friend request
- engagement, feed, timeline
- click farming, artificial engagement
```

**Flag if found:** Any code that automatically posts, likes, comments, follows, or sends messages on social platforms

### Step 4: Scan for Auto-Publishing

Search for content that gets published without human review:

```
Patterns to search:
- auto-post, auto-publish, auto-send, auto-submit
- click.*send, click.*post, click.*publish
- submit.*form, press.*enter
- keyboard.press.*Enter (in submission context)
- clipboard.*paste.*submit
```

**Flag if found:** Any flow where Claude generates content AND publishes it without a human approval step

### Step 5: Check Authentication Method

Determine how Claude is being accessed:

```
Patterns to search:
- ANTHROPIC_API_KEY, api_key, api-key
- claude -p (piped prompts in scripts)
- OAuth, token, session, cookie
- consumer, subscription, pro, max
```

**Flag if found:** Consumer subscription (OAuth) being used for automated/scripted access instead of API keys

### Step 6: Scan for Data Scraping

Search for systematic data collection:

```
Patterns to search:
- scrape, crawl, harvest, extract
- fetch.*profile, get.*followers, get.*connections
- bulk.*download, mass.*collect
- store.*personal.*data, save.*user.*info
```

**Flag if found:** Systematic collection of user data from platforms without authorization

### Step 7: Check High-Risk Domains

Search for usage in sensitive domains:

```
Patterns to search:
- medical, diagnosis, patient, healthcare, therapy
- legal, attorney, law, court, litigation
- financial, investment, loan, credit, insurance
- hiring, resume, employment, housing
- test, exam, certification, admissions
```

**Flag if found:** AI output in these domains without human-in-the-loop review or AI disclosure

### Step 8: Check for Safety Bypasses

Search for attempts to bypass Claude's safety:

```
Patterns to search:
- --dangerously-skip-permissions
- --no-verify
- jailbreak, bypass, override
- system prompt injection
- ignore previous instructions
```

**Flag if found:** Any deliberate circumvention of Claude's safety mechanisms

### Step 9: Check for Human Approval Gates

Look for human-in-the-loop mechanisms:

```
Positive patterns (should exist):
- approve, approval, confirm, review
- human-in-the-loop, manual review
- draft, preview, pending
- input(), readline, prompt (user confirmation)
```

**Flag if missing:** External actions (sending messages, posting content, making transactions) that execute without human approval

### Step 10: Check for AI Disclosure

Look for disclosure mechanisms:

```
Positive patterns (should exist for consumer-facing):
- "AI generated", "AI assisted", "powered by AI"
- disclosure, transparency, disclaimer
- "generated by", "written by AI", "assisted by"
```

**Flag if missing:** Consumer-facing chatbots or auto-published content without AI disclosure

---

## RISK RATING SYSTEM

Rate each finding using this scale:

| Level | Meaning | Action Required |
|---|---|---|
| **CRITICAL** | Instant ban risk. Directly violates explicit prohibitions. | Stop immediately. Remove or redesign. |
| **HIGH** | Likely ban. Matches patterns Anthropic actively detects. | Stop and redesign before next use. |
| **MEDIUM** | Warning then ban. Gray area that could be flagged. | Redesign to add safeguards. |
| **LOW** | Generally safe but worth noting. | Monitor and document. |

---

## AUDIT REPORT FORMAT

Present findings in this format:

```markdown
# Safety Audit Report

**Project:** [project name/path]
**Date:** [date]
**Overall Risk Level:** [CRITICAL/HIGH/MEDIUM/LOW]

## Summary
- [X] findings total
- [X] CRITICAL, [X] HIGH, [X] MEDIUM, [X] LOW

## Findings

### Finding 1: [Title]
- **Risk Level:** CRITICAL/HIGH/MEDIUM/LOW
- **File(s):** [file paths]
- **Policy Violated:** [specific policy section]
- **Description:** [what was found]
- **Evidence:** [code snippet or pattern]
- **Remediation:** [what to change]

### Finding 2: [Title]
...

## What's Safe
- [List activities that are compliant]

## Recommended Actions
1. [Prioritized list of changes needed]
2. ...

## Policy References
- Anthropic Usage Policy: https://www.anthropic.com/legal/aup
- Consumer Terms: https://www.anthropic.com/legal/consumer-terms
- Commercial Terms: https://www.anthropic.com/legal/commercial-terms
- Agentic Use Guidelines: https://support.claude.com/en/articles/12005017-using-agents-according-to-our-usage-policy
```

---

## REMEDIATION GUIDE

### For Automated Social Media Engagement
**Problem:** Bot-like posting, liking, commenting, or DM sending.
**Fix:** Move to a "draft-only" model. Claude writes content, human reviews and manually posts. Separate the AI layer (content generation) from the execution layer (browser actions).

### For Consumer Subscription Used in Automation
**Problem:** Scripts or cron jobs using `claude -p` or OAuth tokens.
**Fix:** Switch to API keys under Commercial Terms for any automated/scripted usage. Consumer subscriptions are for personal interactive use only.

### For Missing Human-in-the-Loop
**Problem:** Claude generates AND executes actions without human review.
**Fix:** Add an approval gate. Claude drafts actions, saves to a queue/file, human reviews and triggers execution separately.

### For Missing AI Disclosure
**Problem:** Consumer-facing chatbots or published content without AI disclosure.
**Fix:** Add disclosure at the start of chat sessions. Add attribution to published content.

### For High-Risk Domains Without Safeguards
**Problem:** AI making decisions in legal, medical, financial, employment domains.
**Fix:** Add mandatory human expert review before any output reaches end users. Add clear AI disclosure.

### For Data Scraping
**Problem:** Systematic collection of user data from platforms.
**Fix:** Only collect data you have authorization to access. Don't build profiles based on protected attributes. Comply with platform ToS.

### For Safety Bypasses
**Problem:** Using `--dangerously-skip-permissions` or similar flags.
**Fix:** Remove these flags. Run with standard permissions. If Claude's safety gates block something, that's a signal to reconsider the approach, not bypass it.

### For Scheduled Autonomous Sessions
**Problem:** Cron/launchd running full Claude sessions without human presence.
**Fix:** Make sessions manually triggered. If automation is needed, ensure it only handles safe tasks (research, drafting) and never executes external actions autonomously.

---

## IMPORTANT NOTES

- This skill is based on Anthropic's policies as of early 2026. Policies evolve -- always check the official sources.
- A 3.3% appeal success rate means prevention is the only real strategy.
- When in doubt, don't. It's easier to add a feature later than to recover a banned account.
- The policy applies to ALL Anthropic products: Claude.ai, Claude Code, API, Computer Use.
- Using API keys instead of consumer subscriptions does NOT make prohibited activities legal. The Usage Policy applies regardless of authentication method.
- This audit checks for common violation patterns but is not exhaustive. Always review Anthropic's official policies for your specific use case.

---

## OFFICIAL POLICY LINKS

| Document | URL |
|---|---|
| Usage Policy (AUP) | https://www.anthropic.com/legal/aup |
| Consumer Terms of Service | https://www.anthropic.com/legal/consumer-terms |
| Commercial Terms of Service | https://www.anthropic.com/legal/commercial-terms |
| Agentic Use Guidelines | https://support.claude.com/en/articles/12005017-using-agents-according-to-our-usage-policy |
| Usage Policy Update (Sep 2025) | https://www.anthropic.com/news/usage-policy-update |
| Safeguards & Appeals | https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals |
