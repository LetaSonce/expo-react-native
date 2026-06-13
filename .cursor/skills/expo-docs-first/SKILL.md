---
name: expo-docs-first
description: >-
  Fetches official Expo SDK 56 documentation via MCP before implementing
  unfamiliar APIs. Use when adding Expo modules, configuring app.json plugins,
  setting up Expo Router, EAS, or any Expo-specific feature where API details
  matter.
---

# Expo Docs First

## Rule

Never guess Expo APIs from training data. Always verify against SDK 56 docs.

## MCP tools (priority order)

1. **`search_documentation`** — find pages by topic
2. **`read_documentation`** — read full page content (paginate with offset if long)
3. **`add_library`** — install + get usage instructions
4. **`learn`** — persist Expo how-to for the session

## Version anchor

This project targets **Expo SDK 56**:

- https://docs.expo.dev/versions/v56.0.0/
- Package versions must match via `npx expo install`

## Common lookups

| Task | Search query |
|------|-------------|
| New module | `"expo-<module>"` |
| Router | `"expo router <topic>"` |
| Config plugin | `"<module> config plugin"` |
| Permissions | `"<module> permissions"` |
| Web support | `"<module> web"` |

## After reading docs

1. Implement minimal working example
2. Note platform limitations (iOS/Android/web)
3. Add config plugin to `app.json` if required
4. Document gotchas in feature README

## Fallback

If MCP is unavailable, fetch:

- https://docs.expo.dev/llms.txt (page index)
- https://docs.expo.dev/versions/v56.0.0/llms-full.txt (full SDK docs)
