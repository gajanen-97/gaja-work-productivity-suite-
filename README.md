# Gaja's Work Productivity Suite

**Version**: 1.0.0  
**Author**: Gaja | MustardAI  
**Purpose**: Professional workflow plugin for AI-powered freelancing and client delivery.

---

## Overview

This plugin bundles four specialised skills and one review agent to support Gaja's freelance AI work — from scoping and researching clients through to building deliverables and winning proposals.

---

## Skills

### vibe-builder
The VIBE framework (Vision, Input, Behaviors, Experience) for building websites and web apps. Use when starting any site, dashboard, SaaS tool, or frontend project. Outputs a VIBE_SPEC.md before writing any code.

**Trigger phrases**: "build me a site", "create an app", "vibe code this", "scaffold this", "new project"

---

### freelance-proposal-writer
Writes winning proposals for Upwork, Fiverr, and direct client outreach. Tailored to Gaja's AI automation niche, Australian tradie client base, and portfolio.

**Trigger phrases**: "write a proposal", "respond to this job posting", "draft a pitch", "help me bid on this"

---

### linkedin-scout
LinkedIn territory reconnaissance using the BPFG methodology. Deep research into professional identity construction, B2B vocabulary emergence, and career signals. Includes 8 scout modes: landscape, deepdive, village, signal, interpret, synthesize, prioritize.

**Trigger phrases**: "/linkedin-scout", "/linkedin-deepdive", "map LinkedIn for [topic]", "find B2B thought leaders on [topic]"

---

### skill-creator
BPFG Skill Architect for building production-ready AI skill files from expertise. Walks through 7 phases and 13 architectural layers from territory definition through to final skill generation.

**Trigger phrases**: "/skill-architect", "/build-skill", "/quick-build", "create a skill", "encode my methodology"

---

## Agent

### proposal-reviewer
Reviews draft freelance proposals against the Freelance Proposal Writer rules. Scores each section (Hook, Bridge, Approach, Proof, CTA) as Strong / Needs Work / Missing, then returns an improved version with tracked changes and reasoning.

**Trigger phrases**: "review my proposal", "check this pitch", "make this proposal stronger", "score my Upwork draft"

---

## Connected Services

This plugin works best with the following connectors active in Cowork:

| Service | Purpose |
|---------|---------|
| **Slack** | Client communication, project updates |
| **Gmail** | Proposal follow-ups, client email drafting |
| **Firecrawl** | Scraping job postings and researching client websites |

---

## Usage Examples

- Paste an Upwork job posting → say "write a proposal for this" → get a ready-to-submit pitch
- Say "review my proposal" + paste draft → get a scored, improved version
- Say "/linkedin-scout" + topic → get full B2B territory map
- Say "build me a tradie site for a Sydney plumber" → get a VIBE spec before any code is written
- Say "/skill-architect" → guided skill file creation from your expertise
