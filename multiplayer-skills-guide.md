                        Grab the markdown version for your agent to read

MULTIPLAYER SKILLS GUIDE
The system for sharing, syncing, and improving AI skills
together with a team.

Skills are the most valuable thing you can build with AI right now. A good one saves two
hours a week. Stack a few and the leverage compounds fast. Remy (AI with Remy) has
built hundreds of them.

This guide breaks down his system for turning scattered skill files into a shared,
version-controlled plugin your whole team can use.

Tools Referenced
   -   Claude Code
   -   Codex
   -   GitHub

What’s a Skill?
A skill is a standard operating procedure for AI. A markdown file that teaches Claude
how to do a repeatable task: your preferences, your format, your steps, your standards.
Without one, you re-explain everything every session. Colors, layout, tone, etc.

Remy's approach: thin agents, thick skills. Keep agent instructions lean. Put all the
detail and context into the skills themselves. Any harness can run a well-built skill.

The Problem
Right now, skills are single-player. You build something brilliant and it lives on your
machine. Your teammate builds something brilliant and it lives on theirs.

Nobody benefits from each other's work. Sharing by Slack or email creates duplicates.
One person improves the skill, the other still has the old version. Drive and Dropbox
require hacky symlinks. Non-technical team members can't set any of it up.

The Fix: GitHub Repo as Plugin
GitHub is Google Drive for code. Create a repo, organize your skills by department, and
set it up as a plugin. Everyone installs it once. Auto-update keeps everyone synced.
When one team member improves a skill, everyone receives the update. When
someone breaks something, version control lets you revert.

The repo structure:

  None
  team-skills/
    brand/
         brand-voice/SKILL.md
         proposal-generation/SKILL.md
    content/
         notion-formatting/SKILL.md
         email-formatting/SKILL.md
    newsletter/
         weekly-research/SKILL.md
         writing/SKILL.md
         tldr/SKILL.md

Skills grouped by department. Each skill is a folder with a SKILL.md file inside it. A
couple of JSON config files turn the repo into a plugin that Claude Code and Codex can
read.

The Setup
   1. Gather your existing skills from ~/.claude/skills/ and any project
       .claude/skills/ folders.
   2. Decide which to include. Exclude anything personal or sensitive - everyone with
       repo access can read every file.
   3. Group them into plugins by department (or one plugin if you have fewer than 10).
   4. Create the GitHub repo (private).
   5. Install as a plugin in Claude Code: /plugin marketplace add then /plugin
       install.
   6. Enable auto-update so changes sync automatically.
   7. Fully restart the app after install - plugins only load on startup.

Remy built a prompt that walks Claude through this entire setup. It handles the repo
structure, the JSON config files, and the verification. Included at the end of this guide.

Personal vs Team Repos
Not every skill belongs in the team repo.

Team repo: Company-owned skills everyone should use. Proposal formatting, brand
voice, email templates, content workflows. This is the source of truth.

Personal repo: Your sandbox. Inbox triage, morning brief, downloaded skills you're
testing, anything too specific to your workflow. Still backed up on GitHub, still
version-controlled, just not shared.

Remy runs both as separate plugins. The team sees one, he sees both.

One more reason to use a repo: backup. Remy lost 150 skills when Claude deleted his
.claude folder. No backups. Hundreds of hours gone. A GitHub repo prevents that.

Skill Chains
Some processes are too big for one skill. Break them into sub-skills that run in
sequence.

Remy's YouTube publish workflow chains three skills: titles → thumbnails →
descriptions. One orchestrator skill runs them in order.

When to chain vs. keep as one skill: if you'd ever want to run a sub-process on its own
(just thumbnails, just descriptions), chain it. If the process only runs as a whole, keep it
as one.

Self-Improvement Loops
Add this block to the bottom of every SKILL.md:

  None
  ## Self-Improvement

  At the end of every run, before ending:
  1. Did any step fail or need a workaround?
  2. Did the user correct or reject anything meaningful?
  3. Did you discover something a future run might need?

  Only propose a change if it meaningfully improves the skill.

Claude reviews its own performance after every run and suggests improvements. You approve
or reject. The skill gets better over time without you actively maintaining it.

In a team repo, one person's improvement updates the skill for everyone.

The Setup Prompt
This prompt walks Claude through converting your existing skills into a GitHub plugin
that works in both Claude Code and Codex. Paste it and follow the steps.

  None
  I want to turn my existing AI skills into a private,
  version-controlled team skill store — a plugin that works
  in BOTH Claude Code and OpenAI Codex, so my whole team
  installs it once and gets every update automatically.

Do this with me step by step:

STEP 0 — INVENTORY
Find my skills (check ~/.claude/skills/ and any project
.claude/skills/ folders — a skill is any folder containing
a SKILL.md). Show me the list, then ask me:
(a) which to include — EXCLUDE anything personal or
    sensitive, because everyone invited to the repo can
    read every file;
(b) how to group them into plugins (e.g. marketing / ops /
    general — or one plugin if fewer than ~10 skills);
(c) a name for the store and my GitHub username or org.

STEP 1 — BUILD THE REPO
Create the folder structure:

  <store>/
    .claude-plugin/marketplace.json
    .agents/plugins/marketplace.json
    <plugin>/
      .codex-plugin/plugin.json
      skills/
        <skill-name>/SKILL.md

Skills must live inside a skills/ subfolder per plugin.
Copy originals, don't move them. Set up the JSON config
files for both Claude Code and Codex. Check every
SKILL.md's frontmatter: name must match the folder name
and needs a description.

STEP 2 — PUT IT ON GITHUB (PRIVATE)
If gh CLI is missing, help me install and authenticate.
Then git init, commit everything, and:
  gh repo create <owner>/<store> --private --source . --push

STEP 3 — TEST BEFORE ANYONE INSTALLS
Clone the repo to a temp folder. Test from the clone, not
the working folder. Verify plugins load in Claude Code
and Codex. Report results and fix anything that fails.

STEP 4 — GENERATE THE TEAMMATE MESSAGE
Write a Slack message with install instructions:
  Claude Code: /plugin marketplace add <owner>/<store>
                /plugin install <plugin>@<store>
  Codex:        codex plugin marketplace add <repo-url>

                 codex plugin add <plugin>@<store>
 Include: accept GitHub invite, authenticate gh CLI,
 fully restart app after install (plugins only load on
 startup).

 STEP 5 — WRITE HOUSE RULES INTO THE README
 - Edit skills HERE and push — never edit installed copies
 - Adding a skill: drop folder in skills/, add path to
    Claude catalog, bump version in Codex plugin.json
 - Full restart required after any plugin update
 - Never commit secrets or API keys

Final Note
Start with the skills you already have. Gather them, group them by department, and
push them to a repo. Get one teammate to install the plugin. Have them improve a skill.
Watch the update land on your machine automatically. That's the moment it clicks.

Want To Learn More?
Follow Remy at aiwithremy.com and on Instagram.

"We're in the Microsoft Word era of skills. Everyone's creating skills.
 They're super valuable, but they just live on everyone's machines."

                                       — Remy

