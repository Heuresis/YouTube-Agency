<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/heuresis-logo-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/heuresis-logo-light.png">
  <img alt="Heuresis" src="docs/assets/heuresis-logo-light.png" width="200">
</picture>

<h1>YouTube Agency</h1>

<p><strong>A whole YouTube team in one folder: ideas, hooks, scripts, thumbnails and the weekly plan.</strong></p>

<p>
  <a href="https://www.heuresis.ai/download"><img src="https://img.shields.io/badge/Download_for_macOS-free_·_beta-000000?style=for-the-badge&logo=apple&logoColor=white&labelColor=000000" alt="Download Heuresis for macOS, free, in beta"></a>
</p>

</div>

<img alt="YouTube Agency at work: a script being drafted" src="docs/assets/hero-workspace.png" width="100%">

## Run it on Heuresis (beta)

The easiest way to use this is the Heuresis app, now in beta. It is free with your own Claude Code, Codex or Ollama.

1. **[Download Heuresis for Mac](https://www.heuresis.ai/download)** and sign in.
2. Open Ask and say **"Set up my YouTube channel."**
3. Answer a few questions about your channel. Then ask for what you need:
   - "Write my next video on how I price my services."
   - "Give me 10 title and thumbnail pairs for this idea."
   - "Plan what I film this week."

Heuresis keeps your channel's files in Drive, drafts in your voice, and never publishes anything without your yes. With a paid plan, the weekly plan and video reviews run on their own in the cloud, with your Mac closed.

## What one video gets

- A researched topic, and a title, thumbnail and first 30 seconds that make the same promise
- A script in your voice, with a pass for where viewers drop off
- An editor's brief, a description and a publish checklist
- A LinkedIn post, Shorts and an email cut from the long video

## Use it in another AI tool

It is all plain files, so any AI that reads a folder can run it. Clone the repo, then:

```bash
./scripts/install.sh --tool claude-code   # or cursor, copilot, gemini-cli, antigravity, opencode, aider, windsurf, openclaw, qwen, kimi
```

Open the folder in that tool and say "Set up my channel." Details for each tool are in [integrations/README.md](integrations/README.md).

## What is in the folder

| Folder | What it holds |
| --- | --- |
| [`agents/`](agents) | 22 roles, from the channel lead to the thumbnail designer |
| [`skills/`](skills) | 35 jobs that each make one thing: a script, a hook, a title pair |
| [`workspace/`](workspace) | Your channel's own files: strategy, voice, proof and the video pipeline |
| [`reference/`](reference) | The methods, examples and benchmarks the skills draw on |

More: [Quickstart](docs/QUICKSTART.md) · [How it is built](docs/ARCHITECTURE.md) · [Write your own skills](docs/SKILL_AUTHORING.md) · [Changes](CHANGELOG.md)

## License

[Heuresis Source License 1.0](LICENSE): free for solo creators, learning and testing. For company use, client work or resale, email [syed@heuresis.ai](mailto:syed@heuresis.ai) first.

Made by [Heuresis](https://www.heuresis.ai).
