# Руководство по учебному проекту Expo Learning Lab

Подробная инструкция: как развернуть проект, настроить AI-агента в Cursor и работать с экспериментами по Expo и React Native.

## О проекте

**Expo Learning Lab** — песочница для изучения фреймворка Expo и React Native. Каждая новая возможность (камера, уведомления, анимации, навигация и т.д.) оформляется как изолированный учебный модуль.

| Параметр | Значение |
|----------|----------|
| Expo SDK | 56 |
| React Native | 0.85 |
| React | 19 |
| Навигация | Expo Router |
| Язык | TypeScript (strict) |

## Требования

- **Node.js** 20.19+ / 22.13+ / 24.3+ (рекомендуется LTS)
- **npm** или yarn / pnpm / bun
- **Cursor** — [cursor.com](https://cursor.com)
- **Expo account** — [expo.dev](https://expo.dev) (для MCP Server)
- Для iOS: macOS + Xcode
- Для Android: Android Studio + эмулятор

## Быстрый старт

### 1. Клонирование и установка

```bash
git clone <your-repo-url>
cd my-app
npm install
```

### 2. Запуск приложения

```bash
npm start
```

Далее в терминале:

- `i` — iOS Simulator
- `a` — Android Emulator
- `w` — Web
- QR-код — Expo Go на физическом устройстве

Отдельные команды:

```bash
npm run ios
npm run android
npm run web
```

### 3. Линтинг

```bash
npm run lint
```

## Структура проекта

```
my-app/
├── AGENTS.md                 # Контекст для AI-агента (архитектура, стиль)
├── CLAUDE.md                 # Импорт AGENTS.md для Claude Code
├── app.json                  # Конфигурация Expo
├── package.json
├── tsconfig.json             # Path aliases: @/* → src/*
│
├── .cursor/
│   ├── mcp.json              # Expo MCP Server (живые данные)
│   └── skills/               # Паттерны и workflow для агента
│
├── docs/
│   └── GUIDE.md              # Это руководство
│
├── src/
│   ├── app/                  # Маршруты Expo Router
│   ├── features/             # Учебные модули (эксперименты)
│   ├── components/           # Переиспользуемые UI-компоненты
│   ├── hooks/                # Общие хуки
│   ├── lib/                  # Утилиты и инфраструктура
│   ├── constants/            # Константы и тема
│   └── types/                # Глобальные типы
│
└── assets/                   # Изображения, шрифты, иконки
```

## Три уровня AI-контекста

Expo рекомендует три уровня контекста для AI-агентов. Все три настроены в этом проекте.

### Уровень 1: Проект — `AGENTS.md`

Файл в корне репозитория. Cursor читает его автоматически при открытии проекта.

Содержит:

- Версию SDK и ссылку на документацию
- Архитектуру папок
- Правила стиля кода и naming conventions
- Роль AI-агента в учебном процессе
- Антипаттерны и чеклисты

**Проверка:**

```
Открой package.json и скажи, какую версию Expo SDK использует проект.
```

Агент должен ответить: SDK 56.

### Уровень 2: Паттерны — Skills (`.cursor/skills/`)

Project skills — workflow-инструкции для повторяющихся задач:

| Skill | Когда используется |
|-------|-------------------|
| `add-experiment` | Добавление нового учебного модуля |
| `expo-docs-first` | Поиск в официальной документации перед реализацией |
| `verify-with-mcp` | Скриншоты и проверка UI через симулятор |

**Официальные Expo Skills** (устанавливаются один раз на машину):

Для Claude Code:

```bash
/plugin install expo@claude-plugins-official
```

Для Cursor — skills из [docs.expo.dev/skills](https://docs.expo.dev/skills/) доступны через Expo plugin. Ключевые: `building-native-ui`, `upgrading-expo`, `native-data-fetching`.

**Пример промпта:**

```
Добавь учебный модуль для expo-haptics с демо вибраций.
```

Агент применит skill `add-experiment` и создаст feature + route.

### Уровень 3: Живые данные — Expo MCP Server

Файл `.cursor/mcp.json` подключает удалённый сервер Expo:

```json
{
  "mcpServers": {
    "expo": {
      "url": "https://mcp.expo.dev/mcp"
    }
  }
}
```

#### Настройка MCP в Cursor

1. Открой проект в Cursor
2. **Cursor Settings → MCP** — убедись, что сервер `expo` виден (из `.cursor/mcp.json`)
3. При первом подключении пройди **OAuth-авторизацию** с аккаунтом Expo
4. Альтернатива: **Cmd+Shift+P → MCP: Add Server → HTTP →** `https://mcp.expo.dev/mcp`
5. **Перезапусти Cursor** после изменения mcp.json

#### Аутентификация

- **Рекомендуется:** Personal Access Token из [expo.dev/settings/access-tokens](https://expo.dev/settings/access-tokens)
- Или логин/пароль Expo при OAuth-flow

#### Что даёт MCP (server capabilities)

| Возможность | Пример промпта |
|-------------|----------------|
| Поиск документации | «Найди в документации Expo как настроить expo-notifications» |
| Установка пакетов | «Добавь expo-camera и покажи пример» |
| EAS Builds | «Покажи логи последнего failed iOS build» |
| EAS Workflows | «Создай CI workflow для сборки на каждый PR» |
| TestFlight | «Покажи feedback из TestFlight» |

#### Локальные возможности MCP (рекомендуется)

Для скриншотов симулятора, тапов и DevTools:

```bash
# Уже установлено: expo-mcp (devDependency)
npx expo whoami || npx expo login
EXPO_UNSTABLE_MCP_SERVER=1 npm start
```

Или отдельный скрипт:

```bash
npm run start:mcp
```

После старта/остановки dev server **переподключи MCP** в Cursor.

**Проверка MCP:**

```
Используй Expo MCP: найди в документации expo-image-picker и объясни в одном предложении, что он делает.
```

## Как добавить новый эксперимент

### Вручную

1. Создай папку `src/features/<название>/`
2. Добавь компоненты, хуки, `index.ts`, `README.md`
3. Создай маршрут в `src/app/<название>/index.tsx`
4. Установи зависимости: `npx expo install <package>`
5. Добавь ссылку на home-экране (`src/app/index.tsx`)
6. При необходимости — config plugin в `app.json`

### С помощью Cursor Agent

```
Добавь учебный модуль для [возможность].
Следуй AGENTS.md и skill add-experiment.
```

Агент сам:

- Найдёт документацию через MCP
- Установит пакеты через `npx expo install`
- Создаст feature-модуль и route
- Добавит testID для верификации

## Соглашения по коду

Подробности — в `AGENTS.md`. Кратко:

| Сущность | Стиль | Пример |
|----------|-------|--------|
| Компоненты | PascalCase | `CameraPreview.tsx` |
| Хуки | use + camelCase | `useCameraPermission.ts` |
| Feature-папки | kebab-case | `image-picker/` |
| Маршруты | kebab-case | `camera-demo.tsx` |
| testID | kebab-case | `take-photo-button` |

Импорты через алиас `@/`:

```typescript
import { Button } from "@/components/ui/Button";
import { CameraDemo } from "@/features/camera";
```

## Полезные промпты для Cursor

| Задача | Промпт |
|--------|--------|
| Новый модуль | «Добавь демо expo-av с воспроизведением звука» |
| Документация | «Прочитай документацию expo-router и объясни typed routes» |
| Навигация | «Добавь tab navigator с Home и Settings» |
| Верификация UI | «Сделай скриншот и проверь, что кнопка видна» |
| Обновление SDK | «Обнови проект до последнего Expo SDK» |
| Деплой | «Как задеплоить это приложение в App Store?» |

## Публикация на GitHub

### 1. Создай репозиторий

```bash
git init   # если ещё не инициализирован
git add .
git commit -m "Initial commit: Expo Learning Lab with AI agent setup"
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

### 2. Что коммитить

**Включить:**

- `AGENTS.md`, `CLAUDE.md`
- `.cursor/mcp.json`, `.cursor/skills/`
- `docs/GUIDE.md`
- Весь `src/`, `assets/`, конфиги

**Не коммитить** (уже в `.gitignore`):

- `node_modules/`
- `.expo/`
- `.env*.local`
- `/ios`, `/android` (генерируются через prebuild)
- Секреты и токены

### 3. README для GitHub

Корневой `README.md` содержит краткое описание и ссылку на это руководство.

## Решение проблем

### MCP не подключается

1. Проверь `.cursor/mcp.json` в корне проекта
2. Перезапусти Cursor
3. Пройди OAuth заново в Settings → MCP
4. Убедись, что есть аккаунт на expo.dev

### Локальные возможности MCP не работают

1. `expo-mcp` установлен: `npm ls expo-mcp`
2. Авторизация: `npx expo whoami`
3. Dev server с флагом: `EXPO_UNSTABLE_MCP_SERVER=1 npm start`
4. iOS Simulator запущен (macOS)
5. Переподключи MCP после рестарта dev server

### Ошибки при установке пакетов

Всегда используй:

```bash
npx expo install <package>
```

Не `npm install expo-*` напрямую.

### Node.js version warning

React Native 0.85 требует Node `^20.19.4 || ^22.13.0 || ^24.3.0`. Обнови Node при предупреждениях EBADENGINE.

## Ссылки

- [Expo Documentation](https://docs.expo.dev/)
- [Expo SDK 56](https://docs.expo.dev/versions/v56.0.0/)
- [Expo Router](https://docs.expo.dev/router/introduction/)
- [AI agents and Expo](https://docs.expo.dev/agents/)
- [Cursor and Expo](https://docs.expo.dev/agents/cursor/)
- [Expo MCP Server](https://docs.expo.dev/eas/ai/mcp/)
- [Expo Skills](https://docs.expo.dev/skills/)
- [Learn Expo Tutorial](https://docs.expo.dev/tutorial/introduction/)
