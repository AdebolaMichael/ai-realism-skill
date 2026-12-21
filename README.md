# AI Realism · Claude skill

A guided, step-by-step Claude skill that writes prompts for **realistic AI images and videos**: candid, phone-footage style moments that look like real life, not an ad.

It asks one question at a time, with a tip, why it matters, a good answer and what to avoid. Then it gives you:

1. **Character sheet prompt** – one consistent reference image of your person
2. **Scene photo prompt** – a candid photo of the moment
3. **Video prompt** (optional) – a multi-speaker scene, with as many beats as you want and your own timing for each

Products and extra people are optional. Image numbers (`@Image1`, `@Image2`…) are assigned for you. Save and resume any project with a project card.

> The skill only writes prompts. It doesn't generate images or videos and spends no credits.

## Install

**Claude app / claude.ai**
1. Download [`ai-realism-skill.zip`](ai-realism-skill.zip) (click it, then the download button).
2. Go to **Settings → Capabilities → Skills → Upload skill** and choose the zip.

**Claude Code**
```bash
git clone https://github.com/AdebolaMichael/ai-realism-skill ~/.claude/skills/ai-realism
```

## Use

Start a chat and type `/ai-realism`, or ask for *"a realistic AI image prompt"*.

At any step you can type: `example` · `skip` · `back` · `show prompts` · `make video` · `project card`

## Prefer a web page?

Use the same system in your browser: **[ai-realism-builder.vercel.app](https://ai-realism-builder.vercel.app)**

---
Made by [TheAM · Adebola Michael](https://github.com/AdebolaMichael) · MIT License
