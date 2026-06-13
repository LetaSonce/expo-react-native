# Expo Learning Lab

Учебный проект для изучения **Expo SDK 56** и **React Native**. Каждая возможность экосистемы оформляется как изолированный эксперимент. Проект настроен для работы с **Cursor AI** как полноценным помощником в разработке.

## Стек

- Expo SDK 56 · React Native 0.85 · React 19
- TypeScript (strict) · Expo Router · Reanimated 4
- React Compiler · Typed Routes

## Быстрый старт

```bash
npm install
npm start
```

| Команда | Действие |
|---------|----------|
| `npm start` | Dev server |
| `npm run ios` | iOS Simulator |
| `npm run android` | Android Emulator |
| `npm run web` | Web |
| `npm run lint` | ESLint |
| `npm run start:mcp` | Dev server с локальным MCP |

## AI-агент в Cursor

Проект настроен по [официальному гайду Expo для Cursor](https://docs.expo.dev/agents/cursor/):

| Уровень | Файл | Назначение |
|---------|------|------------|
| Проект | [`AGENTS.md`](./AGENTS.md) | Архитектура, стиль, naming |
| Паттерны | [`.cursor/skills/`](./.cursor/skills/) | Workflow для экспериментов |
| Живые данные | [`.cursor/mcp.json`](./.cursor/mcp.json) | Expo MCP Server |

**Проверка настройки** — спроси агента:

```
Открой package.json и скажи, какую версию Expo SDK использует проект.
```

## Подробное руководство

Полная инструкция по работе с проектом, настройке MCP, добавлению экспериментов и публикации на GitHub:

**[docs/GUIDE.md](./docs/GUIDE.md)**

## Структура

```
src/
├── app/          # Маршруты Expo Router
├── features/     # Учебные модули (эксперименты)
├── components/   # UI-компоненты
├── hooks/        # Хуки
├── lib/          # Утилиты
├── constants/    # Константы
└── types/        # Типы
```

## Лицензия

См. [LICENSE](./LICENSE).
