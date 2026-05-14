# AGENTS.md

Guidance for coding agents working on this repository.

## Git hygiene

- Keep commits focused and descriptive.
- Do not commit generated coverage directories/files such as `cov_profile` or
  `cov_profile.lcov` unless explicitly requested.
- Check `git status --short` before committing.
- Do not set AI agents or LLM models as authors or co-authors. Add an
  `Assisted-by: AGENT_NAME:MODEL_VERSION` line to the commit message instead.
