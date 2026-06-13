---
name: add-experiment
description: >-
  Adds a new isolated learning experiment (feature module + route + catalog entry)
  to this Expo learning project. Use when the user wants to try a new Expo/RN
  capability, add a demo screen, or explore a library (camera, notifications,
  animations, storage, etc.).
---

# Add Learning Experiment

## When to use

User asks to try, explore, demo, or learn any Expo/React Native feature.

## Workflow

Copy and track progress:

```
- [ ] 1. Research via Expo MCP (search_documentation / read_documentation)
- [ ] 2. Install deps with npx expo install
- [ ] 3. Create feature module in src/features/<name>/
- [ ] 4. Create route in src/app/
- [ ] 5. Add catalog link on home screen
- [ ] 6. Add testID on interactive elements
- [ ] 7. Add feature README.md
```

## Step 1: Research

Before coding, use Expo MCP:

- `search_documentation` — find relevant docs pages
- `read_documentation` — read the official guide
- `add_library` — install with correct SDK version + usage hints

## Step 2: Feature module structure

```
src/features/<feature-name>/
├── components/
│   └── <ComponentName>.tsx
├── hooks/
│   └── use<Name>.ts
├── types.ts
├── index.ts          # re-exports public API
└── README.md         # what we learn, how to run
```

Rules:

- Feature name: `kebab-case` folder (`image-picker`, `reanimated-demo`)
- No cross-imports between features
- Export only what the route needs from `index.ts`

## Step 3: Route file

Keep routes thin — composition only:

```typescript
import { Stack } from "expo-router";
import { CameraDemo } from "@/features/camera";

export default function CameraDemoScreen() {
  return <CameraDemo />;
}
```

For nested layouts, add `_layout.tsx` in the route folder.

## Step 4: Home catalog entry

Add a navigable item on `src/app/index.tsx` linking to the new route.

Use `Link` from `expo-router` or `router.push()`.

## Step 5: Config plugins

If the library needs native config, update `app.json` `plugins` array per official docs.

## Step 6: Verify

```bash
npx expo start
```

Optional with local MCP:

```bash
EXPO_UNSTABLE_MCP_SERVER=1 npx expo start
```

Then use `automation_take_screenshot` to verify UI.

## Feature README template

```markdown
# <Feature Name>

## What we learn
- ...

## Packages
- `expo-...`

## How to run
1. `npm start`
2. Open route `/...`

## Notes
- ...
```
