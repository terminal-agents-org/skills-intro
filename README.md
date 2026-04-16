# Skills: Teach Your Agent New Tricks

*Last updated: April 2026*

## What You'll Learn

In the last module, you typed a prompt to summarize a folder. It worked. But what if you want to do that again tomorrow? And next week? Do you retype it every time?

You don't have to. Terminal agents come with built-in commands for common tasks, and you can teach them entirely new behaviors by writing a small text file called a **skill**. By the end of this module, you'll have:

- Explored your agent's built-in slash commands
- Used a pre-made custom skill that does something no built-in command can
- Created your own reusable skill from scratch

**Why this matters:** A prompt you type once is useful. A skill you write once is useful forever — in every session, for every project that has it.

## Prerequisites

- Completed the [Getting Started](https://github.com/terminal-agents-org/getting-started) module (working agent, VSCode, Git, terminal basics)
- Your terminal agent installed and working

For current plan and access details, see:
- Codex: [Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)
- Claude Code: [Claude Code overview](https://docs.anthropic.com/en/docs/claude-code/overview)

## How to Use This Module

### 1. Clone this repository

Open a terminal and run:

```
git clone https://github.com/terminal-agents-org/skills-intro.git
```

Open the `skills-intro` folder in VSCode: **File > Open Folder** and select `skills-intro`.

> **Tip:** If you have the VSCode `code` command on your PATH, you can also run `code skills-intro` from the terminal.

### 2. Launch your agent

Open the integrated terminal in VSCode (**Ctrl+`** or **View > Terminal**) and start your agent from the `skills-intro` folder:

<details>
<summary><strong>Codex</strong></summary>

```
codex
```

Make sure you're in the `skills-intro` folder when you launch. The agent discovers skills based on where it's started.

</details>

<details>
<summary><strong>Claude Code</strong></summary>

```
claude
```

Make sure you're in the `skills-intro` folder when you launch. The agent discovers skills based on where it's started.

</details>

### 3. Follow the exercises below

Work through the three exercises in order. Each one builds on the previous.

---

## Exercise 1: Explore Built-in Commands

Your agent ships with built-in slash commands — things it can already do without any setup. Let's try a few.

In your agent's prompt (where you type messages), type `/` and see what appears. Then try the commands for your agent:

<details>
<summary><strong>Codex</strong></summary>

| Command | What it does | Try it |
|---------|-------------|--------|
| `/model` | Show or change the active model | See what model you're using and what options are available |
| `/status` | Show current session state (model, approval mode, sandbox) | Get an overview of your agent's configuration |
| `/skills` | List available skills | See what custom skills are loaded — you should see `ascii-art` |

**What you should see:**

- `/model` shows your current model and lets you change it
- `/status` shows a summary including your model, approval mode, and sandbox setting
- `/skills` lists at least one skill: `ascii-art` (the pre-installed demo skill)

</details>

<details>
<summary><strong>Claude Code</strong></summary>

| Command | What it does | Try it |
|---------|-------------|--------|
| `/help` | See available commands and usage info | A natural starting point — see everything your agent offers |
| `/model` | Show or change the active model | See what model you're using and what options are available |
| `/context` | See how your context window is being used | Understand how much of your agent's memory is in use |

**What you should see:**

- `/help` shows a list of available commands and skills (you should see `ascii-art` listed)
- `/model` shows your current model and lets you change it
- `/context` shows a breakdown of context window usage — how much memory the agent is using

</details>

Notice that `/model` exists in both agents — some commands are universal. Others are agent-specific. When in doubt, type `/` and your agent will show you what's available.

> **More commands:** The commands above are just a starting point. Your agent has many more built-in commands. See the full list for your agent:
> - Codex: [Slash commands reference](https://developers.openai.com/codex/cli/slash-commands)
> - Claude Code: [Commands reference](https://code.claude.com/docs/en/commands)

---

## Exercise 2: Use the ASCII Art Skill

Built-in commands are useful, but they're fixed — you can't add new ones or change what they do. Skills are different. Someone can write a small file that teaches the agent an entirely new behavior.

This repo comes with a pre-installed skill called `ascii-art`. Let's try it:

<details>
<summary><strong>Codex</strong></summary>

In Codex, custom skills use a **$** prefix (as opposed to **/** for built-in commands). Type this in your agent session:

```
$ascii-art make a cat
```

You can also find it by running `/skills` and selecting `ascii-art` from the list.

</details>

<details>
<summary><strong>Claude Code</strong></summary>

Type this in your agent session:

```
/ascii-art make a cat
```

</details>

You should see ASCII art appear — a picture made entirely of text characters. Something like:

```
  /\_/\
 ( o.o )
  > ^ <
 /|   |\
(_|   |_)
```

> Your output will look different and will likely be larger than this shortened example — ASCII art varies between runs and models. As long as you see a recognizable picture made of text characters, the skill is working.

### How does this work?

This isn't built into your agent. Someone wrote a small text file — a SKILL.md — that teaches the agent how to make ASCII art. Open it and take a look:

<details>
<summary><strong>Codex</strong></summary>

The file is at `.agents/skills/ascii-art/SKILL.md`:

</details>

<details>
<summary><strong>Claude Code</strong></summary>

The file is at `.claude/skills/ascii-art/SKILL.md`:

</details>

```markdown
---
name: ascii-art
description: Generate ASCII art based on the user's request
---

Create ASCII art of whatever the user asks for. Use only standard ASCII
characters (letters, numbers, punctuation, spaces). Make the art at least
10 lines tall so it is clearly visible in the terminal.

If the user does not specify a subject, make a cat.

Output only the ASCII art — no explanation, no code fences.
```

That's the entire skill. The `---` marks at the top create a metadata section (called "frontmatter") with the skill's name and description. Everything below is plain-language instructions the agent follows when you invoke the skill.

> Notice that the SKILL.md file is identical in both agent paths — only the folder name differs (`.agents/skills/` vs `.claude/skills/`). The skill itself is agent-agnostic; the discovery path is not.

### Built-in command vs. Skill

| | Built-in slash command | Skill |
|---|---|---|
| Created by | Agent developers | You (or anyone) |
| Stored in | The agent itself | A SKILL.md file in your project or home directory |
| Examples | `/help`, `/model`, `/clear` | `ascii-art`, `summarize` |
| Can you modify it? | No | Yes — it's just a text file |
| Available everywhere? | Yes | Depends on where you put it (project vs. personal) |

---

## Exercise 3: Create Your Own Skill

Now you'll create a skill from scratch. You'll make a `summarize` skill that reads files in a folder and produces a structured summary — the same kind of task you did in the [Getting Started](https://github.com/terminal-agents-org/getting-started) module, but packaged as a reusable skill.

> **Project skill vs. personal skill**
>
> The skill you're about to create is a *project skill* — it lives inside this repo and only works when your agent is launched from here. That's perfect for repo-specific workflows.
>
> You can also create *personal skills* that follow you across all projects by putting them in your home directory. We'll stick with project skills for now — personal skills are covered in a future module.

> **Tip:** If your agent asks for permission to create a file or run a command, approve it — this is normal. Terminal agents ask before making changes to your project.

### Step 1: Create the skill folder and file

The easiest way to create the skill is to ask your agent to do it. Copy the instructions below and paste them into your agent session:

<details>
<summary><strong>Codex</strong></summary>

```
Create a file at .agents/skills/summarize/SKILL.md with this exact content:

---
name: summarize
description: Summarize all files in the current folder into a summary.md
---

Read every file in the current working directory. Create a file called
summary.md with the following sections:

## Overview
One paragraph summarizing what this folder contains.

## File Summaries
For each file, a bullet point with:
- **Filename** — one-sentence description of its contents

## Key Takeaways
2-3 bullet points highlighting the most important information across
all files.

Do not include summary.md itself in the summary. Overwrite summary.md
if it already exists.
```

The agent will create the folder structure and file for you.

</details>

<details>
<summary><strong>Claude Code</strong></summary>

```
Create a file at .claude/skills/summarize/SKILL.md with this exact content:

---
name: summarize
description: Summarize all files in the current folder into a summary.md
---

Read every file in the current working directory. Create a file called
summary.md with the following sections:

## Overview
One paragraph summarizing what this folder contains.

## File Summaries
For each file, a bullet point with:
- **Filename** — one-sentence description of its contents

## Key Takeaways
2-3 bullet points highlighting the most important information across
all files.

Do not include summary.md itself in the summary. Overwrite summary.md
if it already exists.
```

The agent will create the folder structure and file for you.

</details>

> **Prefer to do it manually?** In VSCode's Explorer sidebar (left panel), right-click the project root and create the nested folders yourself, then create a `SKILL.md` file inside. The content is the same as above, starting from the `---` line.

Using the agent to extend the agent — that's the idea.

### Step 2: Verify the skill is loaded

Before running your new skill, confirm it was discovered:

<details>
<summary><strong>Codex</strong></summary>

Run `/skills` — you should see both `ascii-art` and `summarize` in the list.

</details>

<details>
<summary><strong>Claude Code</strong></summary>

Run `/help` — you should see `summarize` listed among the available skills.

</details>

If you don't see `summarize`, double-check the file path and make sure the file is named exactly `SKILL.md` (case matters).

### Step 3: Run it

This repo includes some sample files in `exercises/seed-files/` — meeting notes, a task list, and a brainstorm document. Tell your agent to run the summarize skill on them.

The simplest approach is to tell the agent what you want in plain language:

<details>
<summary><strong>Codex</strong></summary>

```
Summarize the files in exercises/seed-files/ using the summarize skill
```

</details>

<details>
<summary><strong>Claude Code</strong></summary>

```
Run /summarize on the files in exercises/seed-files/
```

</details>

The agent will read the skill instructions, go to the seed files, and create a `summary.md` in that folder.

### Step 4: Verify the output

Check that a `summary.md` file now exists in `exercises/seed-files/`. Open it and verify:

- [ ] The file has an **Overview** section with a paragraph about the folder contents
- [ ] The file has a **File Summaries** section mentioning all three files (meeting-notes.txt, tasks.csv, ideas.txt)
- [ ] The file has a **Key Takeaways** section with 2-3 bullet points

Compare your output with `exercises/expected-output/summary-example.md` for reference. The wording will be different — that's expected. What matters is that the structure and coverage match.

### Want to go further?

The summarize skill is a starting point. If you have your own idea for a skill — a code reviewer, a changelog generator, a test scaffolder — ask your agent to help you build it. The process is the same: create a folder, write a SKILL.md, and invoke it. The stage is yours.

---

## Wrap Up

You've now seen three layers of agent capability:

1. **Built-in commands** — what the agent can do out of the box
2. **Pre-made skills** — what someone else taught it to do
3. **Your own skills** — what you teach it to do

A skill is just a text file with instructions. That's the whole trick. Once you've written one, it's available every time you launch the agent from this project.

Before you close out, try one more built-in command. Clear your session to confirm the agent starts fresh and still discovers your new skill next time:

<details>
<summary><strong>Codex</strong></summary>

```
/clear
```

</details>

<details>
<summary><strong>Claude Code</strong></summary>

```
/clear
```

</details>

This resets the session so the agent starts fresh. Think of it as closing a chapter. (If you prefer, simply closing and reopening the agent works too.)

### What's Ahead

Skills go deeper than what we covered here — there are personal skills that work across all your projects, advanced configuration options, and multi-step workflows. The next module covers **instruction files** — how to customize the way your agent *behaves*, not just what it can do.

You've got the foundation. The rest builds on top of it. Check the [terminal-agents-org](https://github.com/terminal-agents-org) page for the latest modules.

## Module Structure

```
skills-intro/
  README.md                              # This file — the full module
  exercises/
    seed-files/
      meeting-notes.txt                  # Sample meeting notes
      tasks.csv                          # Sample task tracker
      ideas.txt                          # Sample brainstorm list
    expected-output/
      summary-example.md                 # Reference output for the summarize skill
  .agents/
    skills/
      ascii-art/
        SKILL.md                         # Pre-installed demo skill (Codex path)
  .claude/
    skills/
      ascii-art/
        SKILL.md                         # Pre-installed demo skill (Claude Code path)
```

## Getting Help

If you get stuck:

1. Re-read the step you're on — each step has a verification check
2. Ask your terminal agent for help (that's what it's there for)
3. Check the expected output in `exercises/expected-output/` to see what you're aiming for
4. Reach out to the learning community
