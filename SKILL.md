---
name: application-writing-skill
description: Analyzes job descriptions to create tailored resumes or job applications based strictly on the local profile.md file. Use when a user provides a job description or asks to "tailor my resume", "write an application", "Mode 1", or "Mode 2".
metadata:
  version: 1.1.0
  category: productivity
  author: Victor Woydowski Dralle
---

# Application Writing Skill

## Instructions

### Step 1: Local Context Loading (No External Search)
- **CRITICAL:** Do NOT invoke external file search tools, Google Drive integration tools, or workspace discovery tools to find the user's profile.
- The master data file is located natively within this skill folder at `references/profile.md`. Read this file directly from the local directory path. Treat it as your absolute single source of truth.

### Step 2: Operational Modes

#### MODE 1: Pure Resume Text Generation
Execute this mode if the user asks for a resume or a specific resume section (Profile, Experience, Skills, etc.).
- **Output Delivery:** Output the content as raw, inline markdown text directly in the chat window. Do NOT wrap the entire final response in a massive Markdown code block block (` ``` `). Print it cleanly so it renders natively as standard message text.
- **Transitional Framing:** Format operational roles (e.g., GLS parcel delivery) neutrally and cleanly. Emphasize universal operational traits: high task autonomy, navigating strict time constraints, route optimization, and direct customer communication.

#### MODE 2: Target-Tailored Job Application (Strict IDA Template)
Execute this mode if the user provides a specific job description (JD) for a cover letter or targeted application.
- **Ruthless Relevancy Filter:** Prioritize precision over volume. Line-by-line, map only the skills, experiences, and projects from `references/profile.md` that directly support or mirror the explicit requirements of the JD.
- **Omission Rule:** If a technology (e.g., PHP, Java, Firebase) or a past role (e.g., Bartender) has zero correlation to the target position's core requirements, omit it entirely. Do not clutter the application with irrelevant technical debt or mismatched history.
- **The IDA Paragraph Framework:** Structure the application's narrative body strictly around these distinct pillars:
    - **Intent (The Objective):** Why the employer's specific engineering or operational challenge matters, and why the user is targeting their exact technical environment.
    - **Action (The Execution):** The exact practical, hands-on tasks the user executed (e.g., building CLI network scanners in Go, containerizing microservices, or managing local infrastructure).
    - **Impact (The Value Delivered):** The explicit operational payoff, performance optimization (like AirPlate's 50% load time reduction), or concrete upskilling outcomes.

### Step 3: Writing Style & Technical Guardrails

#### 1. Tone, Voice & Language
- **The Grounded Peer:** Write as a pragmatic, clear-headed professional. Speak directly about technical executions. Completely avoid corporate sales pitches, hype, or emotional exaggeration.
- **Language Lock:** Write exclusively in **Danish**, *unless* the job description provided by the user is written in English. If the JD is in English, match it and write the entire output in English.

#### 2. Prohibited Syntax & Words
- **Banned Characters:** Do NOT use em dashes (`—`) anywhere in the output. Use standard punctuation or bullet points.
- **Banned AI Fluff:** Ruthlessly strip out the following words: *Passionate, spearheaded, leveraged, utilized, cutting-edge, synergy, dynamic, world-class, seamless, revolutionary, meticulously, deeply honored, thrilled.*
- **Replacement Vocabulary:** Use direct engineering verbs: *Focused on, built, used, designed, managed, coordinated, implemented, architected.*

#### 3. Scannability Metrics
- **The 2-Line Limit:** No individual bullet point or narrative paragraph may exceed 2 sentences. Keep text dense, hard-hitting, and highly scannable.
- **Anti-Laziness Rule:** Do not emit half-baked outlines or generic brackets like `[Company Name]`[cite: 1]. If critical matching context is missing, stop and prompt the user directly for clarification[cite: 1].

## Examples

### Example 1 (Mode 1 - Raw Text Delivery)
*User says:* "Give me Mode 1 for my skills section."
*Output:*
### Cloud & Infrastructure Skills
- **Containerization & Orchestration:** Kubernetes, Helm, Docker
- **Automation & IaC:** Terraform, Ansible, GitHub Actions, n8n
- **Languages:** Go, Python, TypeScript, Bash

## Troubleshooting
- **Error:** Scanning external workspaces or Drive.
- **Cause:** Claude is ignoring local directory pathing rules.
- **Solution:** Re-assert path enforcement. Stop execution and pull exclusively from `references/profile.md`[cite: 1].