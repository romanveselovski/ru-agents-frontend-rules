---
name: blog-author
description: >-
  Universal article pipeline: fact-check against project facts, SEO draft,
  locales if the site is multilingual, narrative rewrite, avoid-ai-writing,
  images, schema, then publish via the project's own CMS. Use when writing
  or publishing a blog post or long-form guide.
disable-model-invocation: true
---

# Автор статей

Пайплайн для любого сайта. Факты — из [project-facts.md](project-facts.md) этого проекта. Не выдумывай продукт, цены и интеграции.

**Качество текста обязательно до публикации:** черновик SEO (шаг 3) — каркас. В прод идут шаги 3c и 3d.

```
- [ ] 1. Вход и факт-чек
- [ ] 2. Ключевые слова (если есть SEO-инструмент)
- [ ] 3. Черновик на языке-источнике
- [ ] 3e. Другие языки сайта (если они есть)
- [ ] 3c. Связный текст — copywriting.md + narrative-rewrite.md
- [ ] 3d. Без AI-штампов — humanize.md + avoid-ai-writing
- [ ] 3b. Проверка локали (для ru — ru-locale-style.md)
- [ ] 4. Каркас статьи по content-template.md
- [ ] 5. Картинки — image-style.md
- [ ] 6. Schema по видимому контенту
- [ ] 7. Публикация способом проекта
- [ ] 8. E-E-A-T / аудит, правки
- [ ] 9. Индексация — если в проекте уже настроена
```

## 1. Вход и факт-чек

1. Прочитай исходник целиком.
2. Прочитай [project-facts.md](project-facts.md). Если файл пустой — заполни из кода и документации сайта, не из памяти.
3. Сверь спорные утверждения в репозитории (поиск по API, i18n, README).
4. Таблица факт-чека: утверждение → источник → ок / убрать / смягчить.

Нельзя: выдуманные цифры, отзывы, «гарантия роста», функции, которых нет.

## 2. Ключевые слова

Если в проекте есть SEO MCP или выгрузка запросов — возьми до 5 рабочих запросов на каждый язык публикации. Семена на языке выдачи, не английские запросы в чужой базе.

Нет инструмента — запросы из брифа и здравого смысла, без фейковых объёмов.

Опционально: [skills/seo-dataforseo/SKILL.md](skills/seo-dataforseo/SKILL.md).

## 3. Черновик

Язык-источник = основной язык сайта (часто `html[lang]`). Структура — [content-template.md](content-template.md). Тон: учитель, не рекламный ролик.

Опционально: [skills/seo-aeo-landing-page-writer/SKILL.md](skills/seo-aeo-landing-page-writer/SKILL.md) — только структура, не тон лендинга «купи сейчас», если это гайд.

## 3e. Локали

Пиши только те языки, которые сайт реально отдаёт. Смысл и факты как у источника, не калька порядка слов. Для `ru` — [ru-locale-style.md](ru-locale-style.md).

## 3c. Связный текст

[copywriting.md](copywriting.md) → [narrative-rewrite.md](narrative-rewrite.md). Каждый H2 — законченная мысль. FAQ — 2–4 предложения. Ошибки — абзацы, не обрывки.

## 3d. Humanize

[humanize.md](humanize.md) и `rules/avoid-ai-writing.mdc`. Правь весь пользовательский текст статьи. Не трогай факты, цены, код, лейблы UI, бренды.

## 5. Картинки

[image-style.md](image-style.md). Логотип и домен — из фактов проекта, не выдуманные.

## 6. Schema

JSON-LD только про то, что есть на странице. HowTo — если есть шаги. FAQ — если есть FAQ. Article/BlogPosting — всегда для статьи.

Опционально: [skills/seo-aeo-schema-generator/SKILL.md](skills/seo-aeo-schema-generator/SKILL.md).

## 7–9. Публикация

Формат файла, CMS, 404, sitemap, IndexNow — как в этом репозитории. Здесь нет привязки к Supabase или одному хосту.

Не публикуй, пока нет короткой заметки по 3c и 3d.

Аудит: [skills/seo-content-auditor/SKILL.md](skills/seo-content-auditor/SKILL.md).
