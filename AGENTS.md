<!-- AGENTS.md -->
# AGENTS.md — agileseason-web

Инструкции для ИИ-агентов (в том числе локальных моделей). Читай целиком перед правками.
Язык общения, комментариев в коде и текстов интерфейса: **русский**.

## 1. О проекте

Канбан-доски поверх GitHub issues («Agile Season»). Пользователь видит список своих досок,
открывает доску (колонки и карточки-issue), перетаскивает карточки, создаёт и редактирует задачи.

- Nuxt 4, **SPA: `ssr: false`** (в `nuxt.config.ts`). Серверного рендеринга нет.
- Vue 3 (`<script setup lang="ts">`), TypeScript, vue-router.
- UI: **Tabler** (`@tabler/core`, Bootstrap-классы) и иконки `@tabler/icons-vue`.
- Drag & drop: `vue-draggable-plus`. Markdown: `markdown-it` (+ `@types/markdown-it`).
- Неразрывные пробелы в тексте: `typograf` (функция `nbsp` в `app/utils/board.ts`).
- Бэкенд: GraphQL (`https://api.agileseason.com/graphql`), авторизация Bearer-токеном.
- Свой GraphQL-клиент в `app/api/graphql.ts` (на `$fetch`). Пакеты `graphql` и `graphql-request` **не используются**, не импортируй их.

## 2. Окружение

Переменные окружения (см. `.env.example`, сам `.env` не коммитить):

| Переменная | Значение |
|---|---|
| `NUXT_PUBLIC_API_MODE` | `mock` или `real`. По умолчанию: dev → `mock`, production → `real` |
| `NUXT_PUBLIC_API_URL` | полный URL GraphQL endpoint (для `real`) |

## 3. Структура (исходники приложения лежат в `app/`)

```
nuxt.config.ts            конфиг, runtimeConfig.public (apiMode, apiUrl, apiToken), тема (cookie/?theme=)
.env.example              шаблон переменных окружения
docs/api-modes.md         описание режимов mock/real
app/
├── app.vue               навбар (ссылка «Доски», переключатель темы), <NuxtPage />
├── pages/
│   ├── index.vue         главная
│   └── boards/
│       ├── index.vue     список досок (карточки)       → /boards
│       └── [id].vue      доска + модалка issue         → /boards/:id и /boards/:id/issues/:issueId
├── api/                  слой API (см. раздел 5)
│   ├── board.ts  assignees.ts  labels.ts  user.ts    фасады, их импортируют страницы
│   ├── client.ts         getApi(): выбирает реализацию по NUXT_PUBLIC_API_MODE
│   ├── http.ts           реальная реализация (GraphQL-запросы)
│   ├── graphql.ts        gql(): POST на NUXT_PUBLIC_API_URL
│   └── types.ts          интерфейс BoardApi и типы параметров
├── mocks/                mock-реализация (stateful, в памяти)
│   ├── api.ts  catalogs.ts  user.ts  board.json
├── utils/                авто-импорт
│   ├── board.ts          mapBoard, mapIssue, makeDescription, nbsp (ответ API → модель UI)
│   ├── markdown.ts       renderMarkdown, setTaskChecked, countTasks
│   ├── boardCard.ts      buildBoardCard (расчёт карточки в списке досок)
│   └── timeAgo.ts        timeAgo, daysSince
├── composables/useCurrentUser.ts   текущий пользователь и его доски (общий ключ)
└── types/board.ts        типы ответа API (Api*) и типы UI (Card, Column, ...)
```

## 4. Маршруты

- `/` — главная; `/boards` — список досок; `/boards/:id` — доска.
- `/boards/:id/issues/:issueId` — **та же доска с открытой модалкой issue**.
  `:issueId` — внутренний `card.id` (тот же, что уходит в `moveIssue`), **не** GitHub `number`.
- Оба URL обслуживает один файл `[id].vue` через `alias` в `definePageMeta`.
  `key: route => \`board-${route.params.id}\`` не даёт странице перемонтироваться при открытии/закрытии модалки.
  `validate` пропускает только числовые `id` и `issueId`. Не ломай эти три настройки.
- Ссылки на доску строй как `/boards/${id}`. Не используй старый префикс `/proto`.

## 5. Слой API — главное правило

Страницы и компоненты импортируют **только** фасады:
`~/api/board` (`fetchBoard`, `moveIssue`, `createIssue`, `updateIssue`), `~/api/assignees`, `~/api/labels`, `~/api/user`.
**Никогда** не импортируй `~/api/http`, `~/mocks/*` или `gql` напрямую из страниц.

Как добавить или изменить метод API (все три шага обязательны):
1. Описать в интерфейсе `BoardApi` и типах параметров — `app/api/types.ts`.
2. Реализовать в `app/api/http.ts` (GraphQL) **и** в `app/mocks/api.ts` — TypeScript потребует обе.
3. Добавить функцию-обёртку в фасад (`app/api/board.ts` и т.п.), имя и сигнатура — как в интерфейсе.

Правила:
- **Не придумывай поля и мутации API.** Если схемы нет — оставь `throw new Error('… не реализована')` с `TODO`, как сделано для `moveIssue` и `updateIssue` в `http.ts`.
- Mock хранит состояние в памяти (перетаскивание, создание, правки меняют «базу» до перезагрузки). Любой `id` доски в mock отдаёт копию `mocks/board.json`.
- Формат ответа mock должен совпадать с реальным API (типы `Api*` в `app/types/board.ts`).
- `getApi()` читает `useRuntimeConfig()` из обработчиков событий — это работает, пока `ssr: false`.

## 6. Модель данных

- `ApiBoard / ApiColumn / ApiIssue` — как приходит с бэкенда; `Column / Card` — модель UI. Преобразование: `mapBoard`, `mapIssue` в `app/utils/board.ts`.
- `Card.id` — внутренний id issue; `Card.number` — номер в GitHub (для отображения `USER/REPO#NUMBER`).
- `Card.body` — полный markdown; `Card.description` — короткий текст для превью на доске (`makeDescription`).
- `Card.subtasks` = `{ done, total }` из чекбоксов в markdown. Меняешь `body` — пересчитывай через `countTasks` (так сделано в `updateBody` в `[id].vue`).
- Цвет метки приходит как hex **без `#`**; на UI добавляется `#` (см. `mapLabel`).
- Цвета карточек — только из `CARD_COLORS`.
- Колонка «Готово» — последняя по `position`. Позиции колонок бывают с пропусками (0, 2, 3 …) — всегда сортируй по `position`. Позиция в `moveIssue` начинается с 1.

## 7. Модалка issue (`app/pages/boards/[id].vue`)

- **Режим создания** — обычная форма, футер с кнопками «Создать» и «Отмена».
- **Режим редактирования** — как в Trello, **без футера и без кнопки «Сохранить»**:
  - заголовок: клик превращает в поле ввода; Enter/blur сохраняют, Esc отменяет; пустое название не сохраняется;
  - описание: рендер markdown, «карандаш» включает textarea с авто-высотой и кнопки «Сохранить»/«Отмена» (Ctrl/Cmd+Enter сохраняет);
  - исполнители, метки, цвет применяются сразу при выборе (watch на `formAssignees`, `formLabels`, `formColor`).
- Любое изменение — **оптимистично**: сначала меняем карточку, потом `persistCard` → `updateIssue` (очередь запросов); при ошибке откат и сообщение «Не удалось сохранить изменения». Новые поля редактирования добавляй по этому же шаблону.
- Открытие/закрытие модалки синхронизировано с URL: `openEdit` делает `router.push`, окно открывает `syncModalWithRoute`; закрытие — `closeIssueModal` (`router.back()` или `replace`). Query (например `?theme=`) сохраняется.
- Esc: обработчик `keydown` на `document` (пока окно открыто). Первый Esc отменяет редактирование заголовка/описания, второй закрывает окно. Не возвращай `@keyup.esc` на само окно.
- Кнопки внутри `<form>` всегда с `type='button'`.

## 8. Markdown (`app/utils/markdown.ts`)

- `renderMarkdown` — `markdown-it` с `html: false`, поэтому результат можно выводить через `v-html`. **`v-html` допустим только для вывода `renderMarkdown`.**
- Чекбоксы `- [ ]` получают `data-line` (номер строки исходного markdown). Клик → `setTaskChecked(body, line, checked)` → `updateBody`. Не ищи чекбоксы регулярками по всему тексту (сломается на блоках кода).
- `countTasks` считает пункты тем же парсером; пункты в блоках кода не считаются.

## 9. Правила кода

1. **Первая строка каждого создаваемого файла — комментарий с путём от корня проекта:**
   `// app/api/types.ts` (ts), `<!-- app/pages/boards/[id].vue -->` (vue, md), `# .env.example`. Если файл уже начинается с такого комментария — не дублируй.
2. Отступ 2 пробела, строки в одинарных кавычках, запятые в конце многострочных литералов. В новых шаблонах Vue атрибуты в **одинарных** кавычках (`class='...'`), как в `app.vue` и `boards/*`.
3. TypeScript строго: без `any`. Индексация массивов может вернуть `undefined` (`noUncheckedIndexedAccess`) — проверяй.
4. Авто-импорт работает только для `app/utils/` и `app/composables/`. Из `~/api/*`, `~/mocks/*`, `~/types/*` импортируй явно через алиас `~/`.
5. Стили — классы Tabler/Bootstrap. Свой CSS только если без него нельзя, в `<style scoped>`.
   Контейнеры страниц — **`container-fluid`** (не `container-xl`/`container-lg`).
6. Иконки — только `@tabler/icons-vue` (проверяй, что иконка существует).
7. Тексты интерфейса на русском. Даты «N назад» — `timeAgo`.
8. Отдельные утилиты и расчёты выноси из шаблона в `app/utils/` (так сделано с `buildBoardCard`) — их проще проверять.
9. Новые зависимости не добавляй без явной просьбы. Если без них не обойтись — скажи об этом в ответе.
10. Делай минимальные правки. Не переписывай файл целиком, если достаточно изменить несколько мест; не трогай форматирование чужого кода.

## 10. Безопасность

- Не коммить `.env`, токены и ключи. Не вставляй реальные токены в код, примеры и ответы.
- `NUXT_PUBLIC_API_TOKEN` — только для разработки; в production нужен нормальный вход (TODO).
- Не отключай `html: false` в `markdown-it` и не выводи пользовательский HTML через `v-html`.

## 11. Известные ограничения и TODO

- В `http.ts` не реализованы мутации `moveIssue` и `updateIssue` (ждут схему бэкенда). Запрос `fetchBoard` написан по типам, корневое поле `board(id:)` — предположение, нужно сверить со схемой.
- Ссылки на логотип и «Вход» ведут на `/boards/42` (константа `defaultBoardPath` в `app.vue`).
- Чекбоксы GitHub кликаются только за сам квадрат (не за текст).
- Несохранённый черновик описания теряется при закрытии модалки кликом по фону.
- Сумма задач в колонках может не совпадать с `stats.openIssuesCount` (разные определения «открытой» задачи).

## 12. Перед завершением задачи

1. Проверь вручную в режиме mock: `/boards`, `/boards/42`, `/boards/42/issues/<id>` (открывается доска и модалка), кнопки «Назад»/Esc.
2. Убедись, что новые импорты резолвятся, а страницы не импортируют `http.ts`/`mocks/*` напрямую.
3. Если менял API — обновлены все три места: `types.ts`, `http.ts`, `mocks/api.ts` (+ фасад).
4. В ответе кратко перечисли изменённые файлы и что осталось непроверенным.
