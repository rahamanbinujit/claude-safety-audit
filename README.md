# Claude Safety Audit

A drop-in safety skill for [Claude Code](https://claude.ai/code) that audits your project against Anthropic's usage policies.

Anthropic banned **1.45 million accounts** in the second half of 2025 alone, with only a **3.3% appeal success rate**. Many developers don't realize their projects violate Anthropic's policies until it's too late.

This skill helps you find violations before Anthropic does.

## What It Does

Add `CLAUDE.md` to your project, then ask Claude:

```
Run a safety audit on this project
```

Claude will systematically scan your codebase and produce a structured report covering:

| Check | What It Looks For |
|---|---|
| Scheduled automation | Cron jobs, launchd agents, GitHub Actions running Claude autonomously |
| Browser automation | Playwright, Puppeteer, Selenium controlling third-party platforms |
| Social media automation | Auto-posting, auto-liking, auto-commenting, auto-DMing |
| Auto-publishing | Content generated and published without human review |
| Authentication method | Consumer subscription misused for scripted automation |
| Data scraping | Systematic collection of user data from platforms |
| High-risk domains | Legal, medical, financial AI without human-in-the-loop |
| Safety bypasses | `--dangerously-skip-permissions` and similar flags |
| Human approval gates | Missing approval steps before external actions |
| AI disclosure | Missing disclosure in consumer-facing or published content |

Each finding is rated **CRITICAL / HIGH / MEDIUM / LOW** with specific remediation steps.

## Install

### Option 1: Copy the file (recommended)

```bash
curl -o CLAUDE-SAFETY.md https://raw.githubusercontent.com/rahamanbinujit/claude-safety-audit/main/CLAUDE.md
```

Then merge it into your existing `CLAUDE.md` or keep it as a separate file.

### Option 2: Clone the repo

```bash
git clone https://github.com/rahamanbinujit/claude-safety-audit.git
cp claude-safety-audit/CLAUDE.md your-project/CLAUDE-SAFETY.md
```

## Usage

Once the file is in your project directory, just ask Claude Code:

```
Run a safety audit on this project
```

Or any of these:
- "Check this project for policy violations"
- "Is this project safe?"
- "Audit this for Anthropic compliance"
- "Check if anything here could get my account banned"

## Example Output

```markdown
# Safety Audit Report

**Project:** my-social-bot
**Date:** 2026-04-01
**Overall Risk Level:** CRITICAL

## Summary
- 4 findings total
- 2 CRITICAL, 1 HIGH, 1 MEDIUM

## Findings

### Finding 1: Automated Social Media Posting
- **Risk Level:** CRITICAL
- **File(s):** scripts/auto-post.py, cron/schedule.sh
- **Policy Violated:** Agentic Use - "Click farming or artificial engagement"
- **Description:** Cron job runs every hour, auto-posts to Twitter via Playwright
- **Remediation:** Move to draft-only model. Claude writes content, human posts manually.

### Finding 2: Consumer Subscription in Cron
- **Risk Level:** CRITICAL
- **File(s):** cron/schedule.sh
- **Policy Violated:** Consumer ToS - automated access prohibition
- **Description:** `claude -p` called from cron using consumer OAuth
- **Remediation:** Switch to API keys for any automated usage.

...
```

## What Policies Are Covered

This skill includes a distilled reference of:

- **Anthropic Usage Policy** (effective Sep 2025) - all 13 categories of prohibited uses
- **Consumer Terms of Service** (effective Oct 2025) - authentication and access rules
- **Agentic Use Guidelines** - specific restrictions for Claude Code, Computer Use, and API agents
- **Known ban triggers** - ranked by severity from community reports and Anthropic's own enforcement disclosures

## Policy Links

| Document | URL |
|---|---|
| Usage Policy | https://www.anthropic.com/legal/aup |
| Consumer Terms | https://www.anthropic.com/legal/consumer-terms |
| Commercial Terms | https://www.anthropic.com/legal/commercial-terms |
| Agentic Use Guidelines | https://support.claude.com/en/articles/12005017-using-agents-according-to-our-usage-policy |
| Safeguards & Appeals | https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals |

## Important Notes

- This skill is based on Anthropic's policies as of early 2026. Policies change -- always verify against official sources.
- Using API keys instead of consumer subscriptions does NOT make prohibited activities legal. The Usage Policy applies to all products.
- This audit catches common patterns but is not exhaustive. Always review official policies for your specific use case.
- Prevention is the only real strategy. With a 3.3% appeal success rate, you don't want to find out the hard way.

## Contributing

Found a policy update or a new violation pattern? PRs welcome.

## License

MIT
