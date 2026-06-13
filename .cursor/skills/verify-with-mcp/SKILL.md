---
name: verify-with-mcp
description: >-
  Verifies Expo app UI and behavior using Expo MCP local capabilities (screenshots,
  tap, find view, devtools, logs). Use after implementing UI changes, when the
  user asks to verify rendering, test interactions, or debug visually.
---

# Verify with Expo MCP

## Prerequisites

1. `expo-mcp` in devDependencies
2. Logged in: `npx expo whoami` or `npx expo login`
3. Dev server with MCP enabled:

```bash
EXPO_UNSTABLE_MCP_SERVER=1 npx expo start
```

4. iOS Simulator running (macOS) or Android emulator
5. Reconnect MCP in Cursor after starting/stopping dev server

## Verification workflow

```
- [ ] 1. Ensure dev server is running with EXPO_UNSTABLE_MCP_SERVER=1
- [ ] 2. Navigate app to the target screen
- [ ] 3. automation_take_screenshot — capture full screen or by testID
- [ ] 4. automation_find_view — inspect element properties
- [ ] 5. automation_tap — test button/interaction by testID or coordinates
- [ ] 6. collect_app_logs — if runtime errors suspected
```

## testID convention

Use `kebab-case` on all interactive elements:

```tsx
<Pressable testID="submit-button" onPress={handleSubmit}>
```

## Tools reference

| Tool | Use when |
|------|----------|
| `automation_take_screenshot` | Visual check after UI change |
| `automation_find_view` | Verify testID, styles, visibility |
| `automation_tap` | Test press handlers |
| `open_devtools` | Debug JS runtime |
| `collect_app_logs` | Native/JS error logs |
| `expo_router_sitemap` | Audit all routes |

## Fix loop

If screenshot shows issues:

1. Identify problem from screenshot / find_view output
2. Fix code
3. Re-screenshot until correct

Do not mark task complete without visual confirmation when UI was changed.
