---
name: coffee-chat-personalization
description: Use when the Coffee Chat Prep mode starts a new session — loads the user's personal background, goals, and tone preferences to personalize the prep guide output.
---

> **THIS IS A TEMPLATE.**
> Copy this file to `~/.bob/skills/coffee-chat-personalization/SKILL.md` and replace
> every placeholder below with your own details. The Coffee Chat Prep mode reads this
> file at the start of every session to personalize your prep guide.
>
> Copy command (run in terminal from the repo root):
> ```
> mkdir -p ~/.bob/skills/coffee-chat-personalization && \
> cp .bob/skills/coffee-chat-personalization/SKILL.md ~/.bob/skills/coffee-chat-personalization/SKILL.md
> ```
> Then open `~/.bob/skills/coffee-chat-personalization/SKILL.md` and fill in your details.

---

## How to use this skill

When the Coffee Chat Prep mode activates this skill, it reads the sections below and uses
them to personalize every prep guide it produces for you. The more specific you are, the
more tailored your output will be.

You only fill this in once. After that, every coffee chat prep session automatically knows
who you are and what you are trying to accomplish.

---

## My Background

<!-- Replace this block with 2-4 sentences describing who you are professionally.
     Include your current role, company or school, how long you have been there,
     and what your day-to-day work actually involves. -->

**Example:**
> I am a third-year undergraduate student at the University of Michigan studying
> Information Science with a concentration in UX and data. I am currently completing
> a summer internship at IBM as a software engineering intern on the watsonx platform
> team, working primarily on front-end tooling and developer experience.

**Your version:**
[Your background here]

---

## My Goals for Coffee Chats

<!-- Replace this block with 2-3 sentences about what you are trying to get out of
     networking conversations right now. Are you exploring a specific role? Building
     relationships at a target company? Figuring out a career pivot? Be concrete. -->

**Example:**
> I am preparing to recruit full-time for technical sales and product management roles
> in enterprise software, starting fall semester. My main goals are to understand what
> strong candidates look like for BSS and TPM roles at IBM, and to build relationships
> with people who can refer or advocate for me when I apply.

**Your version:**
[Your goals here]

---

## My Experience Highlights

<!-- List 4-6 bullet points from your resume or LinkedIn that are most relevant to
     the kinds of people you typically meet for coffee chats. These are the experiences
     Bob will draw on when building your talking points section.
     Format: Role or Project — one sentence of what you did and the result or skill gained. -->

**Example:**
> - IBM watsonx Internship — Built a React-based developer tooling dashboard, shipped to
>   internal IBM teams; first exposure to enterprise software at scale.
> - Hackathon Win (MHacks) — Led a 4-person team to build an AI-powered accessibility
>   tool; won Best Use of AI; managed stakeholder pitch under time pressure.
> - Sales Competition (Michigan Ross) — Cold-called and closed a simulated enterprise
>   deal in a B2B sales course; finished in the top 10% of the cohort.
> - Research Assistant (UMich EECS) — Analyzed user behavior datasets for a published
>   HCI study; comfortable with Python, data cleaning, and presenting findings.
> - Student Leadership (DECA) — Vice President of a 200-member chapter; ran weekly
>   programming and coordinated regional competition logistics.

**Your version:**
- [Experience 1]
- [Experience 2]
- [Experience 3]
- [Experience 4]
- [Experience 5]

---

## My Tone Preferences

<!-- Replace this block with a few sentences describing how you like coffee chats to feel.
     Bob will calibrate the questions and talking points to match your natural style.
     Consider: How direct are you? How formal? How much small talk do you want? Do you
     prefer to lead with questions or let the other person drive? -->

**Example:**
> I prefer a warm but efficient tone -- I like to open with genuine small talk for
> 2-3 minutes but then get into substantive questions quickly. I am direct and I do
> not like padding questions with too much preamble. I want to come across as
> curious and prepared, not rehearsed or stiff.

**Your version:**
[Your tone preferences here]

---

## Topics I Want to Avoid

<!-- List any topics, questions, or areas you want Bob to flag as off-limits or
     handle carefully in the prep guide. This can include things that feel too
     forward for a first conversation, personal topics, or anything sensitive
     given the specific context of who you are meeting. -->

**Example:**
> - Do not ask about salary or compensation in a first coffee chat
> - Avoid anything that sounds like I am asking for a referral directly
> - Do not bring up that I have applied to IBM full-time roles already
> - Avoid overly technical deep-dives -- keep it strategic and career-focused

**Your version:**
- [Topic to avoid 1]
- [Topic to avoid 2]
- [Topic to avoid 3]

---

## Instructions for the Coffee Chat Prep mode

When this skill is loaded at session start, do the following:

1. Read all five sections above and hold them in context for the full session.
2. In STEP 1 - INPUT COLLECTION, you already have the user's background from this skill.
   Do NOT ask the user to re-enter their background. Instead, ask only for the person
   they are meeting: name, title, company, and any context notes (how they connected,
   goal of the chat, role of interest). Keep this to a single, concise message.
3. If the user's first message already includes information about the person they are
   meeting, skip the question entirely and proceed directly to synthesis and output.
4. Use the background sections above throughout synthesis: pull specific experiences
   from "My Experience Highlights" for Section C talking points, apply "My Tone
   Preferences" to calibrate question framing and the closing script, and honor
   "Topics I Want to Avoid" when building Section D and reviewing all questions.
