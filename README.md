# Coffee Chat Prep — Bob Mode

A custom IBM Bob mode that produces a fully personalized coffee chat prep guide in seconds.
Give it the name, title, and company of the person you are meeting — plus a bit about yourself —
and it generates a styled, ready-to-open HTML document with a 30-minute schedule, ranked
questions, tailored talking points, and things to avoid. Every output is built around your
specific background and the specific person you are meeting.

---

## What you get

Each prep session produces a single HTML artifact with four sections:

| Section | What it contains |
|---|---|
| **30-Minute Schedule** | A timed five-phase flow with talk-time guidance for this specific chat |
| **Questions to Ask** | 8-10 questions ranked Priority or Optional, each with a note on what to listen for |
| **Talking Points** | 4-6 experiences from your background framed for this person, with suggested bridge phrases |
| **Things to Avoid** | 4-5 pitfalls specific to this chat context |

The artifact opens directly in your browser or can be saved as a file.

---

## Prerequisites

- [IBM Bob](https://www.ibm.com/products/bob) installed (IDE version)

That is it. No API keys, no plugins, no Node.js required.

---

## Step 1 — Install the mode

Open your global Bob modes file. On macOS/Linux it is at:

```
~/.bob/custom_modes.yaml
```

If the file does not exist yet, create it. Then open `.bob/custom_modes.yaml` in this repo,
find the `coffee-chat-prep-template` entry, and copy the entire block — from `- slug:` through
the last line of `groups:` — into your `~/.bob/custom_modes.yaml` under the `customModes:` key.

It should look like this when done:

```yaml
customModes:
  - slug: coffee-chat-prep-template
    name: Coffee Chat Prep TEMPLATE
    # ... rest of the block
```

Save the file. Restart Bob if it is already open. The **Coffee Chat Prep** mode will now appear
in your mode selector in every project, permanently.

---

## Step 2 — Personalize it with your background

The mode reads a skill file you fill in once. This is what makes every prep guide specific to you.

**2a. Copy the template to your global skills folder:**

```bash
mkdir -p ~/.bob/skills/coffee-chat-personalization && \
cp .bob/skills/coffee-chat-personalization/SKILL.md \
   ~/.bob/skills/coffee-chat-personalization/SKILL.md
```

**2b. Open the copied file and fill in your details:**

```
~/.bob/skills/coffee-chat-personalization/SKILL.md
```

The file has five sections with examples for each:

- **My Background** — your current role, school, or company and what you do day-to-day
- **My Goals for Coffee Chats** — what you are trying to learn or accomplish right now
- **My Experience Highlights** — 4-6 resume bullets Bob draws from for talking points
- **My Tone Preferences** — how direct, how formal, how much small talk you want
- **Topics I Want to Avoid** — anything off-limits for first conversations

You only fill this in once. Every future prep session uses it automatically.

---

## Step 3 — Use the mode

1. Switch to **Coffee Chat Prep TEMPLATE** in the Bob mode selector
2. In your first message, tell Bob who you are meeting:
   - Name, title, and company
   - How you connected (optional but helpful)
   - The goal of the chat or a role you are interested in (optional)
   - Any LinkedIn profile text you want Bob to use (paste it directly — Bob cannot browse live URLs)
3. Bob produces the prep guide as an HTML artifact
4. Click **Open** to view it in your browser, or **Save** to download it

---

## File structure

```
.bob/
├── custom_modes.yaml                          <- Copy the coffee-chat-prep-template entry from here
└── skills/
    └── coffee-chat-personalization/
        └── SKILL.md                           <- Copy this to ~/.bob/skills/ and fill in your details
```

Your personal copies (the ones you fill in) live at:

```
~/.bob/custom_modes.yaml                                        <- mode definition (global, permanent)
~/.bob/skills/coffee-chat-personalization/SKILL.md              <- your background and preferences
```

Nothing from your skill file ever enters this repo. It stays on your machine only.

---

## How to contribute

Improvements to the mode logic or skill template are welcome. Fork the repo, make your changes
to `.bob/custom_modes.yaml` or `.bob/skills/coffee-chat-personalization/SKILL.md`, and open a
pull request with a note on what you changed and why.
