# Deep Research Skill — быстрый старт

Репо: https://github.com/tonyazhuuki/deep-research-skill

## Что это

Скилл для Claude Code, который превращает одного Claude в команду из 10-15 исследовательских агентов. Даёшь тему — получаешь полноценный литобзор с adversarial-проверкой, грейдами доказательств и визуализациями.

Стоимость: ~$3-12 за сессию. На выходе — 15-25 файлов, включая синтез на 300-600 строк.

## Как работает (3 цикла)

**Цикл 1 — Разведка.** 5 SCOUT-агентов параллельно исследуют тему, каждый со своим стилем мышления (аналитик, контрарианец, механист, системщик, прагматик). Потом CRITIC разносит их находки, а STATISTICIAN грейдит методологию исследований.

**Цикл 2 — Закрытие пробелов.** Deep Diver агенты копают в дыры, которые нашёл CRITIC. Проверка конвергенции — достаточно ли согласия между агентами для синтеза.

**Цикл 3 — Синтез.** SYNTHESIZER собирает всё в единый документ. FACT-CHECKER проверяет топ-15 числовых утверждений. Для health-тем автоматически подключается доменный ревьюер.

## Установка

### 1. Скопировать файл скилла

```bash
# Глобально (доступно во всех проектах)
mkdir -p ~/.claude/commands
curl -o ~/.claude/commands/research.md https://raw.githubusercontent.com/tonyazhuuki/deep-research-skill/main/research.md
```

Или клонировать репо и скопировать вручную:

```bash
git clone https://github.com/tonyazhuuki/deep-research-skill.git
cp deep-research-skill/research.md ~/.claude/commands/
```

После этого скилл вызывается как `/research "тема"`.

### 2. (Опционально) Настроить конфиг

Добавить в `CLAUDE.md` проекта:

```markdown
## Research Configuration
- OUTPUT_DIR: ./research_output/
- USER_CONTEXT: ./my_profile.md
- BILINGUAL: true
- SECONDARY_LANGUAGE: ru
```

Без конфига тоже работает — выход в `./research_output/`, английский, без персонализации.

### 3. (Опционально) Профиль пользователя

Для персонализированных исследований (health, nutrition) — заполнить профиль:

```bash
curl -o my_profile.md https://raw.githubusercontent.com/tonyazhuuki/deep-research-skill/main/profile_template.md
```

Заполнить что есть — пустые поля скилл игнорирует. Указать путь в `USER_CONTEXT`.

## Режимы

| Режим | Что делает | Когда использовать |
|-------|------------|-------------------|
| `personalized` | Синтез под твой профиль | «Что мне конкретно делать с X?» |
| `consensus` | Универсальная база доказательств | «Что говорит наука про X?» |
| `consensus+interactions` | + карта взаимодействий | Когда важны перекрёстные эффекты (нутриенты, генетика) |
| `full` | Всё вместе | Глубокий ресёрч: база + взаимодействия + персональный протокол |

## Примеры вызова

```
/research "impact of sleep on cognitive performance"
/research "creatine safety" high 4h
/research "vitamin D supplementation" high 6 consensus
/research "omega-3 fatty acids" high 8 full
```

Формат: `/research [тема] [приоритет] [часы] [режим]`. Без параметров — автоопределение по сложности темы.

## Что на выходе

```
research_output/тема/
├── stream_a-e_*.md        — отчёты 5 скаутов
├── _critic_review.md      — adversarial-разбор
├── _methods_review.md     — грейды методологии
├── deep_dive_1-2_*.md     — закрытие пробелов
├── synthesis.md           — главный документ (300-600 строк)
├── consensus_reference.md — база доказательств (если consensus)
├── interaction_map.md     — карта взаимодействий (если interactions)
├── _fact_check.md         — проверка числовых утверждений
├── unknowns_and_next.md   — что неизвестно + следующие шаги
├── data/*.csv             — датасеты
├── figures/*.png          — визуализации
└── scripts/*.py           — скрипты анализа
```

## Headless-режим (фоновый запуск)

Для долгих ресёрчей — запуск без интерфейса:

```bash
claude --dangerously-skip-permissions -p "/research тема priority hours mode" 2>&1 | tee /tmp/research.log
```

Лучше в `tmux`/`screen`, чтобы не зависеть от терминала.
