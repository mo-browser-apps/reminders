@AGENTS.md

## MoControl

This repository belongs to MoControl organization `df83b7c43c7c81c6f26dbf6cd89cd8e3be34e1eef6154612777f6d95abfff5b0`, app `be36996cbbe2f5e949c5a2c6384049c14530b9e4d92029c9e59e187595a5595e`.
Use the `mocontrol` MCP connection to verify the app and current permissions. If needed,
authenticate through `/mcp` in Claude Code. Follow the repository's development and PR rules.

For publication and release status, use the `mocontrol-release` skill in
`.claude/skills/mocontrol-release/SKILL.md`. Only create or retry a release when the user
explicitly requests it. For code-only work, suggest publishing afterward but make no
release mutation. Never merge implicitly; OAuth consent is not permission to publish.

## Drover

This repository belongs to Drover organization `2347b3a98351bd92d2b64b862b88a74bf0e98e5aeca246f864d75a966497e94d`, app `2dd0c5a62bfd9ca1938cead83777a3f564000440bad6c37ba1c15d4df79385c9`.
Use the `drover` MCP connection to verify the app and current permissions. If needed,
authenticate through `/mcp` in Claude Code. Follow the repository's development and PR rules.

For publication and release status, use the `drover-release` skill in
`.claude/skills/drover-release/SKILL.md`. Only create or retry a release when the user
explicitly requests it. For code-only work, suggest publishing afterward but make no
release mutation. Never merge implicitly; OAuth consent is not permission to publish.

Drover owns `.github/workflows/release.yml` and `.drover/release.mjs`. Never edit, replace
or regenerate them, even where other instructions in this repository say to set up release
workflows (for example with `npm run add github-actions`). They are updated from the app's page
in Drover.
