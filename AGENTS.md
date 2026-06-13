---
description: 
alwaysApply: true
---

# Expo Learning Lab — Agent Instructions

Учебный проект для изучения **Expo SDK 56** и **React Native 0.85**. Цель — пробовать все возможности экосистемы Expo и React Native. AI-агент Cursor используется как полноценный помощник в разработке.

## Документация (источник истины)

Перед написанием кода читай актуальную версионную документацию:

- **SDK 56**: https://docs.expo.dev/versions/v56.0.0/
- **Expo Router**: https://docs.expo.dev/router/introduction/
- **Индекс документации**: https://docs.expo.dev/llms.txt
- **AI + Expo**: https://docs.expo.dev/agents/

Не полагайся на устаревшие паттерны из training data. При сомнениях — используй **Expo MCP Server** (`search_documentation`, `read_documentation`, `add_library`).

## Стек проекта

| Технология | Версия |
|------------|--------|
| Expo SDK | 56 |
| React | 19.2 |
| React Native | 0.85 |
| TypeScript | strict |
| Навигация | Expo Router (file-based) |
| Анимации | Reanimated 4 |
| Жесты | react-native-gesture-handler |
| Компилятор | React Compiler (включён в app.json) |
| Typed routes | включены (experiments.typedRoutes) |

## Роль AI-агента

Агент должен:

1. **Предлагать и реализовывать** учебные эксперименты с Expo/RN-модулями.
2. **Следовать архитектуре** проекта (см. ниже), не ломая изолированность экспериментов.
3. **Устанавливать зависимости** только через `npx expo install <package>` — никогда `npm install` для Expo-пакетов.
4. **Проверять документацию** через MCP перед использованием незнакомого API.
5. **Объяснять решения** кратко, когда добавляется новая возможность (что это, зачем, как запустить).
6. **Не over-engineer** — минимальный рабочий пример для изучения, без лишних абстракций.

## Архитектура

```
src/
├── app/                    # Маршруты Expo Router (только routing + screen composition)
│   ├── _layout.tsx         # Root layout
│   ├── index.tsx           # Home / каталог экспериментов
│   └── <route>/            # Экраны и вложенные группы
├── features/               # Изолированные учебные модули
│   └── <feature-name>/
│       ├── components/     # UI, специфичный для фичи
│       ├── hooks/          # Хуки фичи
│       ├── utils/          # Утилиты фичи
│       ├── types.ts        # Типы фичи
│       └── index.ts        # Публичный API модуля
├── components/
│   ├── ui/                 # Переиспользуемые примитивы (Button, Card, Text)
│   └── layout/             # Screen, Container, Section
├── hooks/                  # Общие хуки проекта
├── lib/                    # Инфраструктура (storage, api clients)
├── constants/              # Тема, конфиг, enum-ы
└── types/                  # Глобальные типы
assets/                     # Изображения, шрифты, иконки
```

### Правила архитектуры

- **`src/app/`** — только файлы маршрутов. Логика и UI выносятся в `features/` или `components/`.
- **`features/`** — каждый эксперимент (камера, уведомления, анимации) живёт в своей папке. Фичи не импортируют друг друга напрямую.
- **Экран = композиция**: route-файл импортирует из `features/<name>` и собирает экран.
- **Общий код** — в `components/`, `hooks/`, `lib/`. Не дублировать между фичами.
- **Платформенный код** — файлы `.ios.tsx`, `.android.tsx`, `.web.tsx` рядом с базовым файлом.
- **Новый эксперимент** — создай feature-модуль + route + пункт в каталоге на `index.tsx`.

### Именование маршрутов (Expo Router)

- Файлы маршрутов: `kebab-case` (`camera-demo.tsx` → `/camera-demo`)
- Группы: `(tabs)`, `(experiments)` — без влияния на URL
- Динамические: `[id].tsx`, catch-all: `[...slug].tsx`
- Layout-файлы: `_layout.tsx`

## Стиль кода

### TypeScript

- `strict: true` — без `any`, без `@ts-ignore` без веской причины.
- Явные типы для props, API-ответов, navigation params.
- `interface` для object shapes, `type` для unions/intersections.

### React / React Native

- Только функциональные компоненты.
- Именованный `export function Component()` — предпочтительнее default export для компонентов.
- Хуки — в начале компонента, без условий.
- Стили — `StyleSheet.create()` в том же файле или в `*.styles.ts` для больших экранов.
- Не использовать `inline styles` для статичных значений.
- `testID` на интерактивных элементах (нужно для MCP automation и тестов).

### Импорты

```typescript
// 1. React / RN
import { useState } from "react";
import { View, Text, StyleSheet } from "react-native";

// 2. Expo / сторонние библиотеки
import { Image } from "expo-image";
import { Stack } from "expo-router";

// 3. Внутренние — через алиасы
import { Button } from "@/components/ui/Button";
import { useCamera } from "@/features/camera/hooks/useCamera";
```

- Path alias: `@/*` → `src/*`, `@/assets/*` → `assets/*`
- Сортировка импортов: внешние → внутренние (VS Code настроен на organize imports).

### Форматирование

- Двойные кавычки для строк.
- Trailing comma в многострочных структурах.
- Semicolons — да.
- Отступ — 2 пробела.

## Naming conventions

| Сущность | Стиль | Пример |
|----------|-------|--------|
| Компоненты | PascalCase | `CameraPreview.tsx` |
| Хуки | camelCase, префикс `use` | `useCameraPermission.ts` |
| Утилиты | camelCase | `formatDate.ts` |
| Константы (примитивы) | SCREAMING_SNAKE_CASE | `MAX_RETRY_COUNT` |
| Константы (объекты) | camelCase | `themeColors` |
| Типы / интерфейсы | PascalCase | `CameraSettings` |
| Enum-ы | PascalCase | `PermissionStatus` |
| Feature-папки | kebab-case | `features/image-picker/` |
| Route-файлы | kebab-case | `app/camera-demo.tsx` |
| UI-примитивы | PascalCase файл | `components/ui/Button.tsx` |
| testID | kebab-case | `testID="take-photo-button"` |

## Работа с зависимостями

```bash
# Expo-пакеты — ТОЛЬКО так:
npx expo install expo-camera expo-notifications

# Обычные npm-пакеты:
npm install zustand
```

После добавления нативного модуля — проверь, нужен ли config plugin в `app.json`.

## Команды разработки

```bash
npm start              # Expo dev server
npm run ios            # iOS simulator
npm run android        # Android emulator
npm run web            # Web
npm run lint           # ESLint (npx expo lint)
```

### Локальные возможности MCP (скриншоты, automation)

```bash
EXPO_UNSTABLE_MCP_SERVER=1 npx expo start
```

Требует `expo-mcp` в devDependencies и авторизации `npx expo login`.

## Три уровня AI-контекста в проекте

| Уровень | Файл | Назначение |
|---------|------|------------|
| Проект | `AGENTS.md` (этот файл) | Архитектура, стиль, стек, правила |
| Паттерны | `.cursor/skills/` | Workflow для экспериментов и фич |
| Живые данные | `.cursor/mcp.json` → Expo MCP | Документация, EAS, automation |

### Expo Skills (официальные, на машине)

Установи один раз: `/plugin install expo@claude-plugins-official` (Claude Code) или следуй [docs.expo.dev/skills](https://docs.expo.dev/skills/).

Ключевые skills: `building-native-ui`, `upgrading-expo`, `native-data-fetching`, `expo-deployment`.

## Чеклист для нового эксперимента

1. Создать `src/features/<name>/` с компонентами и хуками.
2. Добавить route в `src/app/<name>/index.tsx` (или файл маршрута).
3. Установить пакеты через `npx expo install`.
4. Добавить ссылку в каталог на home-экране.
5. Добавить `testID` на ключевые элементы.
6. Кратко задокументировать в `src/features/<name>/README.md` (что изучаем, как запустить).

## Ограничения и антипаттерны

- Не коммитить `.env`, токены, credentials.
- Не редактировать `/ios` и `/android` напрямую (CNG / prebuild).
- Не смешивать несколько несвязанных экспериментов в одной фиче.
- Не добавлять глобальный state manager без явного запроса.
- Не удалять `AGENTS.md`, `.cursor/mcp.json`, skills без согласования.

## Полезные промпты для Cursor

```
Добавь учебный модуль для expo-camera с preview и кнопкой съёмки.
Поищи в документации Expo как настроить deep linking для scheme myapp.
Сделай скриншот симулятора и проверь, что кнопка отображается.
Обнови проект до последнего Expo SDK и исправь breaking changes.
```
