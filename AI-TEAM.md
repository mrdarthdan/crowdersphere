# AI team brief: CrowderSphere

Three AI tools work on this repo. Claude leads and makes every change; Gemini reviews; a local model (Qwen 3.5 9B) drafts bulk content. Helpers receive this file as context.

## What this project is
CrowderSphere, an open-source cross-platform desktop app (Tauri) for writing WordPress posts locally with formatted photos and video, then publishing them. Feature ideas and bugs are tracked as GitHub Issues.

## Roles
- **Claude**: builds features and fixes, prepares releases, writes release notes.
- **Gemini**: reviews each release before it is published: code quality, WordPress API handling, and anything that could lose a user's draft.
- **Local model**: test posts and fixtures, docs and README drafts.

## What a Gemini release review checks
- Draft safety: saving, autosave and recovery never lose work.
- WordPress REST API calls: auth, errors, media upload failures.
- Credentials stored safely; no secrets in the repo.
- Cross-platform paths and installer behaviour.

## Rules
- Reviews list findings; they never edit the repo.
- Local-model output is checked by Claude before it is committed.
