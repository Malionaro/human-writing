# Human Writing — Claude Code Skill

A multilingual Claude Code skill for making writing clearer, more natural, and less formulaic while preserving the author's meaning and voice.

Trigger it by starting a request with **`ANSLAP`**, or ask Claude to humanize, naturalize, or improve a text.

## What it does

- Detects the language of the supplied text and normally keeps that language.
- Works across languages Claude can reliably understand and generate.
- Preserves meaning, factual details, intent, register, and personal voice.
- Improves idiom, rhythm, sentence variety, and readability.
- Removes unnecessary filler, repetitive transitions, canned phrasing, and overly templated structure.
- Avoids artificial typos, forced slang, and needless over-editing.

It is a writing-quality tool, not an AI detector or detector-evasion tool. No rewrite can guarantee how an AI-detection system will classify a text.

## Install

### Personal installation (all projects)

Clone this repository:

```bash
git clone https://github.com/Malionaro/human-writing.git
```

Copy the skill folder into Claude Code's personal skills directory.

**Windows PowerShell:**

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse ".\human-writing\.claude\skills\human-writing" "$HOME\.claude\skills\"
```

**macOS / Linux:**

```bash
mkdir -p ~/.claude/skills
cp -R ./human-writing/.claude/skills/human-writing ~/.claude/skills/
```

### Project installation (one project only)

Copy `.claude/skills/human-writing/` from this repository into the root of your project. Commit that folder if the whole team should use it.

Restart Claude Code if the skill does not appear immediately.

## Usage

```text
ANSLAP

I think this project has become unnecessarily complicated,
and we should reconsider the current approach.
```

Claude should return the revised text directly, normally without an explanation.

You can also specify a mode:

```text
ANSLAP — light edit: [text]
ANSLAP — keep my wording, only fix grammar: [text]
ANSLAP — make this more formal: [text]
ANSLAP — natural rewrite in French: [text]
```

## Repository structure

```text
.claude/
└── skills/
    └── human-writing/
        └── SKILL.md
README.md
LICENSE
```

## License

MIT. See [LICENSE](LICENSE).
