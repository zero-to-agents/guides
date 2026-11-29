![Zero to Agents](../../assets/banner.png)

# EP12 · Claude Code skills: teach your AI agent a task once (free, local)

**Zero to Agents** · Level 3 · Mac · (video link added when the episode goes live)

> Claude Code skills turn a repeated task into one slash command. Write a SKILL.md, allow only the commands it needs, and run it on a free local model with Ollama.

## What you'll have at the end

A Claude Code skill that writes release notes from your git history, run with one slash command on a free local model, with only the commands it needs allowed.

## Before you start

- Finish [EP07](../ep07-claude-code-local/) first.
- Finish [EP11](../ep11-mcp-servers/) first.
- A Mac you can install software on (you'll need your password).

**Tested with:** macOS 26.6.2 (Apple silicon, 16 GB VM), ollama 0.40.18, claude_code 2.1.332, model qwen3.5:9b

## Steps

### 1. Demo repo

First, a small project with some history. Two files, three commits, and a tag called v zero point one, so the skill knows where the last release ended.

```zsh
mkdir -p ~/skills-demo && cd ~/skills-demo && git init -q
echo "# Greeter" > README.md && git add . && git commit -qm "Start the greeter" && git tag v0.1
echo 'print("hi")' > greet.py && git add . && git commit -qm "Add greet.py"
echo 'print("hola")' > saludo.py && git add . && git commit -qm "Fix: add a Spanish greeting"
git log --oneline
```

### 2. Write the skill

Now the skill. It goes in dot claude slash skills, in a folder named after it: changelog. The name and description sit between three dashes. Then four steps: find the last tag, list the commits since then, group them into fixed and added, and write the file. Each command is its own step, and that matters in a moment. One safety rail. The skill needs two git commands that only read, so we allow exactly those in dot claude slash settings dot json. Allow rules match simple commands, which is why each one got its own step. Nothing else runs without asking.

```zsh
mkdir -p .claude/skills/changelog && cat > .claude/skills/changelog/SKILL.md <<'EOF'
---
name: changelog
description: Write release notes for the commits since the last git tag.
---
1. Run: git describe --tags --abbrev=0 (this is the last tag)
2. Run: git log --oneline <last tag>..HEAD
3. Group the commits under "Fixed" (messages starting with Fix) and "Added".
4. Write the result to RELEASE_NOTES.md, one bullet per commit.
EOF
cat > .claude/settings.json <<'EOF'
{"permissions": {"allow": ["Bash(git log:*)", "Bash(git describe:*)"]}}
EOF
python3 -m json.tool .claude/settings.json > /dev/null && echo valid
```

### 3. Run the skill

Start Claude Code in accept edits mode, so it can write files. Answer the first-run questions, and trust this folder. Type slash, and there's our skill, with its description. Run it. The first answer takes a few minutes on a small model, so we skip ahead. It finds the last tag, lists the commits since then, and writes the release notes. No prompts, because it only used the commands we allowed.

```zsh
ollama launch claude --model qwen3.5:9b -- --permission-mode acceptEdits
```

Then type this into Claude Code:

> /changelog

### 4. Check

Back in the shell, check the file. Every commit since the tag, grouped and ready to paste.

```zsh
cat RELEASE_NOTES.md
```

## Quick reference

**What a skill is**

- A skill = a folder with SKILL.md
- Name + description + steps
- Loaded only when needed
- Run it with /name

**Safety rails**

- Skills are instructions, not code
- Allow only what the skill needs
- Review shared skills like code
- Don't reuse built-in names

## Troubleshooting

- /changelog doesn't show up: the skill must be at .claude/skills/changelog/SKILL.md in the folder you start Claude Code in, with name and description in the block at the top, between the two lines of three dashes.
- Your skill name clashes with a built-in command (e.g. /release-notes): pick another name; the slash menu shows both and you may run the wrong one.
- It asks before every git command: the allow list goes in .claude/settings.json, e.g. "Bash(git log:*)". Allow only read-only commands the skill needs.
- It still asks for a git command you allowed: the agent combined commands, e.g. git log $(git describe ...). Allow rules match simple commands; put each command in its own step.
- The first answer takes minutes on a small local model: that's the model thinking; later steps are fast.

## Next

Continue with [EP13]().

---

Made by [Zero to Agents](https://www.youtube.com/@zerotoagents). Narrated by an AI voice and produced with AI agents; every command was run for real on a clean machine. Found a step that no longer works? Open an issue.
