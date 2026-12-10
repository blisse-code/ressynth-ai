# Changelog

Every version is published as a GitHub release when a merge changes the version in `package.json` (`.github/workflows/auto-release.yml`). Add a `## <version>` section here in the same change.

## 1.0.0

First versioned release of ResSynth AI, which turns usability-test recordings into structured insight reports with specialised AI agents.

- Upload video or audio up to 750 MB.
- A supervisor picks a strategy from the configured models: multi-agent (a media model reads the raw file, a reasoning model synthesises), transcript-based (Groq Whisper first), or single model.
- Providers: Gemini, Kimi, Qwen, Claude, Groq and OpenRouter, with a fallback chain when one fails or runs out of tokens.
- Token use tracked per provider with cost estimates; Google Drive upload; deploys to Vercel.
