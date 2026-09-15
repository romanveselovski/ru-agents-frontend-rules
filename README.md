# ru-agents-frontend-rules

Это набор `AGENTS.md`, правил Cursor `.mdc` и навыков для тех, кто отдаёт агенту вёрстку и правки сайта. Файлы кладёшь в проект один раз. Cursor, Claude Code, Codex, Copilot и Windsurf читают `AGENTS.md`. Cursor ещё подхватывает `.cursor/rules/*.mdc`.

Пакет не привязан к стеку. Подойдёт чистый HTML с CSS, подойдут React, Vue, Svelte и Astro. Если в чате просишь иначе, побеждает чат.

Английская версия: [agents-frontend-rules](https://github.com/romanveselovski/agents-frontend-rules).

<p align="center">
  <a href="https://github.com/romanveselovski/ru-agents-frontend-rules/stargazers"><img src="https://img.shields.io/github/stars/romanveselovski/ru-agents-frontend-rules?style=for-the-badge" alt="Звёзды GitHub"></a>
  <img src="https://img.shields.io/badge/AGENTS.md-есть-0f172a?style=for-the-badge" alt="AGENTS.md есть">
  <img src="https://img.shields.io/badge/Cursor-.mdc_rules-000?style=for-the-badge" alt="Правила Cursor mdc">
  <img src="https://img.shields.io/badge/WCAG-2.2_AA-0052cc?style=for-the-badge" alt="WCAG 2.2 AA">
  <img src="https://img.shields.io/badge/язык-русский-d52b1e?style=for-the-badge" alt="Русский язык">
</p>

## Зачем это

Без пакета агент снова собирает один и тот же сайт. Первый экран фиолетово-синий, шрифт Inter, на главной фейковые «10 000+ клиентов» и призыв «открой будущее». Тема только светлая, страница 404 как у хостинга, у полей нет подписей. На ноутбуке выглядит терпимо, на телефоне разъезжается. Нет `lang`, нет канонического адреса, разметка schema висит на контенте, которого на странице нет.

Когда пакет лежит в репозитории, агент начинает с обязательного. Сначала тезис и токены, потом первый блок. Тексты продукта и интерфейс проходят через `avoid-ai-writing`. Светлая и тёмная тема есть с первого каркаса. Своя 404 отдаёт код HTTP 404. У форм остаются подписи, сводка ошибок и введённые значения. Вёрстка сначала под телефон, поля 16px, JSON-LD только на то, что видно.

Ориентиры те же, что у спецификаций: WCAG 2.2 (W3C), Core Web Vitals (web.dev), Google Search Central, ARIA APG Dialog, OWASP CSP.

## Установка

Команды запускай из корня проекта. Для macOS и Linux один фрагмент, для PowerShell другой. Если клонировать не хочется, файлы можно скопировать руками.

**macOS / Linux**

```bash
git clone --depth 1 https://github.com/romanveselovski/ru-agents-frontend-rules.git /tmp/ru-agents-frontend-rules
mkdir -p .cursor/rules .cursor/skills
cp /tmp/ru-agents-frontend-rules/rules/*.mdc .cursor/rules/
cp /tmp/ru-agents-frontend-rules/AGENTS.md ./
cp -R /tmp/ru-agents-frontend-rules/skills/. .cursor/skills/
rm -rf /tmp/ru-agents-frontend-rules
```

**Windows (PowerShell)**

```powershell
git clone --depth 1 https://github.com/romanveselovski/ru-agents-frontend-rules.git $env:TEMP\ru-agents-frontend-rules
New-Item -ItemType Directory -Force -Path .cursor\rules, .cursor\skills | Out-Null
Copy-Item $env:TEMP\ru-agents-frontend-rules\rules\*.mdc .cursor\rules\
Copy-Item $env:TEMP\ru-agents-frontend-rules\AGENTS.md .\
Copy-Item $env:TEMP\ru-agents-frontend-rules\skills\* .cursor\skills\ -Recurse -Force
Remove-Item $env:TEMP\ru-agents-frontend-rules -Recurse -Force
```

**Вручную**

1. Скопируй `rules/*.mdc` в `<проект>/.cursor/rules/`
2. Скопируй `AGENTS.md` в корень сайта или влей в уже существующий
3. Этот README не копируй, если в проекте уже есть свой
4. Скопируй папки из `skills/` в `.cursor/skills/` (правила ссылаются на `skills/<имя>/SKILL.md`)
5. Для блога: `skills/blog-author/` и заполненный `project-facts.md`

Агент читает файлы в `rules/*.mdc`. Этот README и `AGENTS.md` только подсказывают, что где лежит.

## Файлы правил

Каждый `.mdc` это ограничение, не учебник. Таблица ниже индекс. Строки «Всегда включено» подхватываются в каждом чате.

| Файл | Что делает |
| --- | --- |
| `00-core.mdc` | Твой запрос важнее правил. Не выдумывать стек. Всегда включено. |
| `01-greenfield.mdc` | Первый проход пустого сайта: токены, 404, обе темы. Всегда включено. |
| `karpathy-guidelines.mdc` | Короткие правки. Всегда включено. |
| `14-design.mdc` | Токены, шрифты, без штампа AI-UI |
| `15-color-scheme.mdc` | Светлая и тёмная палитры, обе обязательны |
| `16-ux.mdc` | Nielsen и Material по взаимодействию. Не скин Google. |
| `avoid-ai-writing.mdc` | Аудит AI-штампов в UI, HTML/TSX и docs |
| `52-copy.mdc` | Короткие тексты UI: кнопки, title, 404 |
| `53-content.mdc` | Статьи и блог. Детали в `blog-author/` |
| `10-components.mdc` | Один примитив на роль. Экраны из них. |
| `11-layout-chrome.mdc` | Общий header/footer, landmarks, skip-link, своя 404 |
| `12-interactive-states.mdc` | Hover, pointer, pressed, focus, disabled |
| `13-navigation-logo.mdc` | На главной лого не ссылка на себя |
| `20-forms.mdc` | Лейблы, ошибки, состояния submit |
| `21-feedback.mdc` | Один toast, один tooltip, один modal |
| `22-system-states.mdc` | Loading, empty, error, success |
| `30-accessibility.mdc` | WCAG 2.2 AA |
| `31-semantic-seo.mdc` | Семантика, краулинг, schema, паритет mobile |
| `40-responsive.mdc` | Mobile-first, тач, safe-area, `dvh` |
| `41-images-media.mdc` | CLS, lazy, srcset, видео |
| `42-performance.mdc` | Core Web Vitals, сначала mobile |
| `50-security-privacy.mdc` | XSS, секреты, трекеры, cookies |
| `51-i18n.mdc` | `lang`, локаль, hreflang + x-default |

## Навыки (`skills/`)

Навык это дополнительное чтение под конкретную задачу. Стек проекта из-за навыка не меняй, даже если в тексте фигурирует React. Если в репозитории уже React или Next, открывай `frontend-developer`.

| Навык | Когда |
| --- | --- |
| `frontend-design` | UI с нуля, нужен тезис эстетики |
| `antigravity-design-expert` | Глубина, стекло, motion |
| `frontend-developer` | В репо уже React или Next |
| `frontend-lighthouse` | Просили Lighthouse CI на production |
| `seo-aeo-schema-generator` | JSON-LD на то, что реально на странице |
| `seo-geo` | Цитаты в AI-поиске, robots для ботов, `llms.txt` |
| `blog-author` | Пишешь статью |

## Чего здесь нет

Это правила поведения агента на фронтенде. Ими не заменить бэкенд-кит, стартер Next, брендбук, юридический текст cookie-баннера или выгрузку Front-End Checklist, Opquast и WCAG 3.

## Звёзды

GitHub поднимает в поиске репозитории со звёздами. Если пакет уже в проекте, звезда ставится здесь: [ru-agents-frontend-rules](https://github.com/romanveselovski/ru-agents-frontend-rules).

## Источники

Большинство нумерованных файлов в `rules/` я написал сам. Несколько навыков и правил взяты из чужих открытых репозиториев. Авторство остаётся у них. Копии здесь могут быть короче и подогнаны под эту раскладку папок.

| Файл здесь | Откуда |
| --- | --- |
| `rules/karpathy-guidelines.mdc` | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills), по [заметкам Андрея Карпатого](https://x.com/karpathy/status/2015883857489522876) про ошибки LLM в коде |
| `rules/avoid-ai-writing.mdc`, `skills/blog-author/skills/avoid-ai-writing/` | [conorbronsdon/avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) (MIT). Список слов из [brandonwise/humanizer](https://github.com/brandonwise/humanizer) |
| `skills/frontend-design/` | Публичный навык `frontend-design` (Apache 2.0). Ещё [anthropics/skills](https://github.com/anthropics/skills) |
| `skills/antigravity-design-expert/` | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) |
| `skills/frontend-developer/` | Навык React/Next из сообщества, то же семейство, что [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) |
| `skills/frontend-lighthouse/` | [stareezy-1/frontend-architecture-skill](https://github.com/stareezy-1/frontend-architecture-skill) (MIT) |
| `skills/seo-geo/`, `skills/blog-author/skills/seo-dataforseo/` | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) |
| `skills/seo-aeo-schema-generator/`, `skills/blog-author/skills/seo-aeo-*` | [mrprewsh/seo-aeo-engine](https://github.com/mrprewsh/seo-aeo-engine) |
| `skills/blog-author/skills/seo-content-auditor/` | Навык SEO из сообщества, тот же круг |

Если это твой исходник и нужна другая строка или файл надо убрать, открой issue.

## Лицензия

MIT на этот пакет, если лицензия исходника не говорит иначе.

`skills/frontend-design/` остаётся [Apache 2.0](skills/frontend-design/LICENSE.txt). Файлы из чужих репозиториев сохраняют лицензию оригинала.
