# AI Weekly Update - 2026-11-30

Generated: 2026-11-30T16:40:44+09:00

Period: 2026-11-23 ~ 2026-11-30

## 3줄 요약

- Claude Code Changelog: Changed in a future release, on or after November 30, 2026: plugin marketplaces in managed extraKnownMarketplaces will auto-update by default. To opt one out, set "autoUpdate": fa...
- Anthropic API Release Notes: We’ve deprecated fast mode for Claude Opus 4.8, with removal on November 30, 2026. After removal, requests to claude-opus-4-8 with speed: "fast" will return an error. To continue...
- OpenAI Model Release Notes: November 24, 2026 Healthcare model configurations in the OpenAI API Healthcare model configurations are now available in the OpenAI API. These configurations tailor models such as...

## 주요 변경 후보

| Date | Source | Change |
| --- | --- | --- |
| 2026-11-30 | [Claude Code Changelog](https://code.claude.com/docs/en/changelog) | Changed in a future release, on or after November 30, 2026: plugin marketplaces in managed extraKnownMarketplaces will auto-update by default. To opt one out, set "autoUpdate": false on its entry Windows: Changed start-... |
| 2026-11-30 | [Claude Code Changelog](https://code.claude.com/docs/en/changelog) | Deprecated fast mode for Opus 4.8 as of October 30, 2026; it will be removed on November 30, 2026. After removal, fast mode requests on Opus 4.8 return an error and do not fall back to standard Opus 4.8. Migrate to Opus... |
| 2026-11-30 | [Anthropic API Release Notes](https://docs.anthropic.com/en/release-notes/api) | We’ve deprecated fast mode for Claude Opus 4.8, with removal on November 30, 2026. After removal, requests to claude-opus-4-8 with speed: "fast" will return an error. To continue using fast mode, migrate to Claude Opus... |
| 2026-11-30 | [Anthropic API Release Notes](https://docs.anthropic.com/en/release-notes/api) | We announced the deprecation of the Claude Sonnet 4.5 model ( claude-sonnet-4-5-20250929 ), with retirement on the Claude API scheduled for November 30, 2026. We recommend migrating to Claude Sonnet 5.5 . Read more in M... |
| 2026-11-25 | [Claude Code Changelog](https://code.claude.com/docs/en/changelog) | 2.1.332 November 25, 2026 Added Added skills from MCP servers (beta). They show as server:skill in the / menu; other skills keep their names Added a PreSkillShellCommand hook event that can refuse a skill or command’s i... |
| 2026-11-25 | [Claude Code Changelog](https://code.claude.com/docs/en/changelog) | {"page":{"pagePath":"en/changelog","slug":"/en/changelog","pageMetadata":{"title":"Claude Code changelog","sidebarTitle":"Changelog","description":"Release notes for Claude Code, including new features, improvements, an... |
| 2026-11-24 | [OpenAI Model Release Notes](https://help.openai.com/en/articles/9624314-model-release-notes) | November 24, 2026 Healthcare model configurations in the OpenAI API Healthcare model configurations are now available in the OpenAI API. These configurations tailor models such as Astra and Sol for healthcare use cases.... |
| 2026-11-24 | [OpenAI Codex GitHub Releases](https://github.com/openai/codex/releases/tag/rust-v0.172.0) | New Features - Follow thread links from search results and transcripts to open saved conversations and nested agents in the terminal. (62332) - Press Tab to complete arguments for supported slash commands. For example,... |
| 2026-11-24 | [Anthropic API Release Notes](https://docs.anthropic.com/en/release-notes/api) | On November 24, 2026, a fix for an undercount of project activity in the Claude Enterprise Analytics API will go live. The Get Chat Project Usage Preview with links to the API reference available — press Tab until focus... |
| 2026-11-23 | [Claude Code Changelog](https://code.claude.com/docs/en/changelog) | 2.1.331 November 23, 2026 Added Added Code Mode support in terminal sessions on Amazon Bedrock, Google Cloud’s Agent Platform, Microsoft Foundry and Claude Platform on AWS Added oidc.groups_jsonpath to the Claude apps g... |
| 2026-11-23 | [Anthropic API Release Notes](https://docs.anthropic.com/en/release-notes/api) | November 23, 2026 A fix is live for an undercount of web searches in the List User Activity Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. endpoint of the Cl... |


## 업데이트가 감지된 출처

Anthropic API Release Notes, Claude Code Changelog, OpenAI Codex GitHub Releases, OpenAI Model Release Notes


## 참고

- 이 리포트는 `ai-updates/sources.json`에 등록된 공식 changelog와 release note 페이지에서 생성됩니다.
- 기본 요약기는 날짜가 붙은 항목을 자동 추출합니다. 공급사가 페이지 구조를 바꾸면 source URL이나 파싱 전략을 조정하세요.
- 더 자연스러운 한국어 요약을 원하면 repository secret에 `OPENAI_API_KEY`를 추가하세요.
