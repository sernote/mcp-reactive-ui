# MCP Reactive UI
**Универсальный веб-интерфейс к любым сервисам, которые пользователь подключает через MCP.**  
Похоже на “Swagger UI / Postman / Retool”, но источником интеграций выступают **MCP-серверы**, а интерфейс **сам перестраивается** по мере подключения/изменения возможностей.

---

## Зачем это
Сегодня MCP-серверы дают стандартизированный способ описывать:
- **Tools** (операции) с входными схемами (JSON Schema)
- **Resources** (данные/объекты для чтения)
- **Prompts** (шаблоны)

Идея проекта:  
**подключаешь MCP-сервер → система сканирует capabilities → UI “подстраивается” без ручной разработки экрана под каждый сервис.**

---

## Что это такое по сути
Это **“контейнер” UI + прокси/хаб**, куда пользователь добавляет произвольные MCP-серверы как плагины:

- Пользователь подключает один или несколько MCP-серверов (Git, Calendar, CRM, Weather, DB, что угодно).
- Платформа строит единый **Capability Graph**.
- UI отображает:
  - каталог инструментов и ресурсов
  - формы ввода по JSON Schema
  - результаты и историю вызовов
  - управление правами и подтверждениями
- Опционально: быстрый LLM улучшает UX (группировки, “рецепты”, навигация).

---

## Ключевые принципы дизайна (чтобы не было хаоса)
1) **Стабильный каркас UI всегда одинаковый**  
   (Connections / Search / Tools / Log / Permissions).  
   Динамика — только внутри контента.

2) **LLM не “рисует фронт”.**  
   LLM генерирует только **маленькую UI-спеку (JSON)** и/или план действий.  
   Рендеринг всегда детерминированный.

3) **Zero-trust к MCP-серверам и контенту.**  
   Всё “опасное” — через политики и подтверждения, а не “на совести модели”.

---

## Режимы интерфейса
### 1) Explorer mode (дефолт)
- Список подключений и capabilities
- Каталог tools/resources/prompts
- Автогенерированные формы по `inputSchema`
- Просмотр результатов + Activity Log

### 2) Chat mode (чат как “пульт управления”)
- Центральный чат
- Справа: закрепленные tools, контекст, последние результаты, approvals
- Чат умеет:
  - управлять UI (переключать режимы, закреплять панели, создавать дашборды)
  - выполнять действия через tools (с подтверждениями)

### 3) Dashboard mode (виджеты)
- Набор виджетов: “tool form + viewer результатов”
- Быстрое выполнение частых операций

---

## Как перестраивается UI (реактивность)
### Протокольная реактивность
- MCP сервер может сигналить, что список tools изменился.
- Мы пересчитываем Capability Graph → делаем diff → обновляем UI без перезагрузки.

### “Смысловая” реактивность (опционально через быстрый LLM)
- После подключения/изменения capabilities LLM предлагает:
  - удобные группы (“Weather”, “Calendar”, “Git”, “CRM”)
  - короткие labels
  - примеры входов
  - “recipes” (мультишаговые сценарии)
- Применение — через “Apply layout” (и всегда есть Undo).

---

## Архитектура
### A) MCP Hub (backend, обязательно)
Задачи:
- Управление соединениями с MCP-серверами
- Нормализация и хранение Capability Graph
- Выполнение tools от имени пользователя
- Хранение секретов (токены/ключи) **только на backend**
- Политики безопасности и прав
- Единый API для фронта (WebSocket/HTTP)

**Важно:** фронтенд никогда не должен получать секреты.

### B) UI Runtime (frontend)
- Стабильный shell: Connections / Search / Log / Permissions
- Генерация форм из JSON Schema
- Result viewers: raw/json/table/cards + “download artifact”
- Лента действий (audit-friendly)

### C) Policy Engine (backend модуль)
- allow/deny на уровне:
  - сервера
  - tool
  - категории tool (read vs write-like)
- режимы:
  - auto-allowed (безопасные read-only)
  - requires approval
  - denied
- лимиты: rate limit, timeouts, размер payload

### D) Chat Orchestrator (опционально, но ключевой флагман)
- Классификатор намерения:
  1) UI-команда
  2) План вызова tools
  3) Обычный Q&A
- Выдаёт **строго структурированные** спец-объекты:
  - `UIActionSpec`
  - `ToolPlanSpec`

---

## Форматы (контракты), которые держат систему стабильной

### 1) Capability Graph (упрощённо)
- servers[]
  - id, name, trustLevel
  - tools[]
    - name, description, inputSchema
  - resources[]
  - prompts[]
- permissions
  - per server/tool policy

### 2) UIActionSpec (чат управляет UI)
> LLM может выдавать это, UI применяет детерминированно.

```json
{
  "type": "ui.actions",
  "version": 1,
  "actions": [
    { "op": "setViewMode", "value": "chat" },
    { "op": "pinTool", "tool": "calendar_find_free_slots" },
    { "op": "openPanel", "panel": "toolForm", "tool": "get_weather" }
  ]
}
```

### 3) ToolPlanSpec (чат планирует вызовы)
> Выполнение — только через policy engine и approvals.

```json
{
  "type": "tool.plan",
  "version": 1,
  "steps": [
    {
      "tool": "calendar_find_free_slots",
      "input": { "date": "2026-02-18", "durationMin": 30 },
      "requiresApproval": true
    },
    {
      "tool": "calendar_create_event",
      "input": { "title": "Sync", "start": "...", "end": "..." },
      "requiresApproval": true
    }
  ]
}
```

---

## UX: что пользователь реально делает

### Подключение сервиса
1) Нажал **Connect**
2) Выбрал/ввел MCP endpoint
3) Прошел “wizard” секретов (OAuth/token)
4) Увидел список tools/resources
5) UI перестроился

### Использование через Explorer
- Выбрал tool → форма сама собралась → Run → результат → запись в логе

### Использование через Chat
- “переключи в чат и закрепи календарь + погоду” → UIActionSpec → Apply/Undo
- “найди свободное окно завтра и поставь созвон” → ToolPlanSpec → approve → выполнено

---

## Безопасность (MVP must-have)
**Цель:** даже если MCP-сервер/контент вредоносен, платформа должна быть устойчивой.

1) **Секреты только на backend**
2) **Политики и подтверждения**
   - write-like tools → всегда approval
3) **Аудит-лог**
   - кто / когда / какой tool / input / output / approve?
4) **Изоляция серверов**
   - таймауты, rate limit, лимит размера ответа
   - желательно отдельные воркеры/процессы на сервер
5) **Защита от prompt injection / indirect injection**
   - контент из ресурсов считать “untrusted”
   - модель не должна иметь права менять политики
6) **Safe rendering**
   - экранирование HTML
   - download через sandbox

---

## Технологический скелет (предложение)
- Frontend: Next.js / React
- Backend: Node.js (ws/http), отдельный модуль MCP Hub
- Schema forms: JSON Schema → React form renderer
- State sync: WebSocket события (`capabilitiesChanged`, `toolCallStarted`, `toolCallFinished`)
- Хранилище: SQLite/Postgres для log + connections metadata
- Secrets: env/vault/OS keychain (в dev достаточно env)

---

## Структура репозитория (пример)
```
/apps/web            # Next.js UI
/apps/hub            # MCP Hub API
/packages/ui-runtime # schema→form, viewers, layouts
/packages/policy     # permissions, approvals, rate limits
/packages/chat       # orchestrator + specs
/packages/types      # CapabilityGraph, UIActionSpec, ToolPlanSpec
```

---

## Quickstart (dev)
> Псевдо-команды, конкретику подберёте под стек.

```bash
pnpm install
pnpm dev
```

`.env.local` (идея):
- HUB_PORT
- DB_URL
- DEFAULT_POLICY (например: “confirm write-like”)
- (опционально) ключи провайдеров быстрых моделей для layout/chat

---

## Roadmap
### MVP
- [ ] Connect/disconnect MCP servers
- [ ] Tools list + form generator из inputSchema
- [ ] Tool execution + results viewer
- [ ] Activity Log
- [ ] Permissions: allow/confirm/deny per tool
- [ ] Chat mode (минимум): ответы + ToolPlanSpec + approvals
- [ ] UIActionSpec (минимум): `/chat`, `/explorer`, pin/unpin

### V1
- [ ] Layout engine (LLM → UI spec) + Apply/Undo
- [ ] Dashboard mode
- [ ] Multi-server search (по tools/resources)
- [ ] Plugin system для кастомных viewers (таблица/граф/канбан)
- [ ] Recipe builder (мультишаговые сценарии)

### V2
- [ ] Песочница/изоляция по серверам (воркеры)
- [ ] Registry + 1-click connect (если появится стандарт/каталог)
- [ ] Collaboration (шэринг layouts/recipes)
- [ ] Policy templates (enterprise-style)

---

## Open questions (на будущее)
- Как классифицировать tools на read vs write-like (эвристики + ручная разметка)?
- Как хранить “user layouts” и мигрировать при изменении tool schemas?
- Как делать “умные viewers” без LLM (по типам данных) + с LLM (по семантике)?

---

## License
TBD (MIT/Apache-2.0)
