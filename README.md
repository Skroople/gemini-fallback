# gemini-fallback

A [Claude Code](https://claude.com/claude-code) skill that sends work Claude cannot do itself to Gemini, through Google's [Antigravity CLI](https://antigravity.google/docs/cli/install) (`agy`).

Ask Claude for a poster or a transcript as you normally would. Claude writes the prompt, Gemini does the part Claude can't, and Claude checks the result before showing it to you.

## What it can do

| Task | Works |
|---|---|
| Generate images | Yes |
| Edit an existing image | Yes |
| Transcribe and describe audio | Yes |
| Describe video | Yes |
| Generate video or speech | No, `agy` has no tool for it |

Tested on macOS with `agy` 1.5.30. The Windows and Linux instructions follow Google's docs but have not been tested yet. If something breaks there, please open an issue.

## Install

**1. Install the Antigravity CLI**

macOS:

```bash
brew install --cask antigravity-cli
```

Linux:

```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

Windows (PowerShell):

```powershell
irm https://antigravity.google/cli/install.ps1 | iex
```

**2. Sign in with your own Google account**

Open a new terminal and run:

```bash
agy login
```

If it gives you a code, paste it only into that terminal, never into a chat.

**3. Add the skill**

The same command works in Bash, zsh and PowerShell:

```bash
git clone https://github.com/Skroople/gemini-fallback "$HOME/.claude/skills/gemini-fallback"
```

Start a new Claude Code session afterwards. [ffmpeg](https://ffmpeg.org/download.html) is optional; the skill uses it to measure exact times in audio.

## Use

Ask for what you want:

- "Make a 3:4 poster for a coffee shop with the headline GÜNAYDIN"
- "Transcribe meeting.m4a and label the speakers"
- "What happens in demo.mp4?"

To call it directly, type `/gemini-fallback` followed by the task.

## How it picks a model

Claude lists the models your account has with `agy models` and picks one for the task: a fast one for images and short clips, a larger one for audio with several speakers. If it isn't sure, it looks up current comparisons online. Name a model in your request to choose it yourself.

## Good to know

- **Privacy:** the files and prompts for these tasks go to Google. The skill tells Claude to ask first when something looks confidential.
- **Quota:** usage counts against your own Antigravity limits. `agy usage` shows what is left.
- **Accuracy:** in our tests Gemini got the words right, but not always the times or the non-speech sounds. Check names, numbers and timestamps that matter.

## Update

```bash
git -C "$HOME/.claude/skills/gemini-fallback" pull
```

## License

[MIT](LICENSE). Not affiliated with Google or Anthropic.
