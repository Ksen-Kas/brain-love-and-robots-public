# Персональная метаболическая аналитика: CGM + AI + Wearables

Автоматический пайплайн, который объединяет данные непрерывного мониторинга глюкозы, дневника питания и Apple Watch в единый аналитический отчёт.

**Цель:** Не просто смотреть на кривую сахара, а понять **почему** она такая — наложить еду, активность, стресс и сон, и найти персональные паттерны.

**Стек:** Telegram Bot + n8n + GPT-4o Vision + Airtable + Apple Watch + CGM-сенсор + Python (reportlab + matplotlib) + LLM-промпт.

---

## Оглавление

1. [Общая архитектура](#общая-архитектура)
2. [Telegram-бот для трекинга питания](#слой-1-telegram-бот-для-трекинга-питания)
3. [Apple Watch (Wearable данные)](#слой-2-apple-watch-wearable-данные)
4. [CGM (Непрерывный мониторинг глюкозы)](#слой-3-cgm-непрерывный-мониторинг-глюкозы)
5. [Аналитический движок (Python)](#слой-4-аналитический-движок-python)
6. [Визуализация — графики matplotlib](#слой-5-визуализация--графики-matplotlib)
7. [Генерация PDF-отчёта (reportlab)](#слой-6-генерация-pdf-отчёта-reportlab)
8. [AI-промпт для глубокого анализа](#слой-7-ai-промпт-для-глубокого-анализа)
9. [Примеры реальных инсайтов](#примеры-реальных-инсайтов)
10. [Как воспроизвести](#как-воспроизвести)

---

## Общая архитектура

```
┌─────────────────────────────────────────────────────────────────────┐
│                     СБОР ДАННЫХ (автоматический)                   │
│                                                                     │
│  📱 Telegram Bot          ⌚ Apple Watch           💉 CGM-сенсор    │
│  ┌─────────────────┐     ┌─────────────────┐     ┌──────────────┐  │
│  │ Фото еды        │     │ Пульс, HRV      │     │ Глюкоза      │  │
│  │ → GPT-4o Vision │     │ Шаги, тренировки │     │ каждые 5 мин │  │
│  │ → КБЖУ + GI/GL  │     │ SpO2, стресс     │     │ 16 дней      │  │
│  └────────┬────────┘     │ State of Mind    │     └──────┬───────┘  │
│           │              └────────┬────────┘            │          │
│           ▼                       │                      │          │
│  ┌─────────────────┐              │                      │          │
│  │ Airtable        │              │                      │          │
│  │ (база питания)  │              │                      │          │
│  └────────┬────────┘              │                      │          │
│           │                       │                      │          │
└───────────┼───────────────────────┼──────────────────────┼──────────┘
            │                       │                      │
            ▼                       ▼                      ▼
┌───────────────────────────────────────────────────────────────────┐
│                      ЭКСПОРТ ДАННЫХ                               │
│                                                                   │
│  Airtable → CSV          Health Auto Export     Приложение CGM    │
│  (Meal Log — 17 полей)   → JSON                 → Excel (.xlsx)  │
└───────────────────────────┬───────────────────────────────────────┘
                            │
                            ▼
┌───────────────────────────────────────────────────────────────────┐
│                АНАЛИЗ + ГЕНЕРАЦИЯ ОТЧЁТА                          │
│                                                                   │
│  Python-скрипт (generate_pdf_v3.py)                              │
│  ┌───────────────────────────────────────────────────────────┐    │
│  │ 1. Загрузка 3 потоков данных (Excel + CSV + JSON)         │    │
│  │ 2. Расчёт 8 гликемических метрик (TIR, CV, GMI, MAGE...) │    │
│  │ 3. Постпрандиальный отклик per-meal (8 метрик на приём)   │    │
│  │ 4. Ночной профиль: гипо, dawn, fasting, ночная CV        │    │
│  │ 5. Перекрёстные корреляции:                               │    │
│  │    - прогулка vs. без (нормализация на грамм углеводов)   │    │
│  │    - алкоголь: немедленный vs. отложенный 6-12ч эффект    │    │
│  │    - стресс: State of Mind → глюкоза без еды              │    │
│  │    - HRV как маркер инсулиновой эффективности             │    │
│  │ 6. 6 эвристик глубокого анализа per-meal                  │    │
│  │ 7. Рекомендательный движок (5 правил, приоритизация)      │    │
│  │ 8. 4 типа графиков (matplotlib, 170-180 dpi)              │    │
│  │ 9. PDF A4 (reportlab, 4 страницы)                         │    │
│  └───────────────────────────────────────────────────────────┘    │
│                                                                   │
│  + AI-промпт (metabolic-analysis-v1.md)                          │
│  ┌───────────────────────────────────────────────────────────┐    │
│  │ 7-слойный аналитический фреймворк для LLM                │    │
│  │ Загрузить данные + промпт → глубокий markdown-отчёт       │    │
│  └───────────────────────────────────────────────────────────┘    │
│                                                                   │
└─────────────────────────┬─────────────────────────────────────────┘
                          │
                          ▼
                    📊 PDF-ОТЧЁТ (4 страницы)
                    ├─ Стр.1: Обзор + 24ч таймлайн + метрики
                    ├─ Стр.2: Ночной профиль + карточки per-meal
                    ├─ Стр.3: Перекрёстный анализ
                    └─ Стр.4: Рекомендации
```

---

## Слой 1: Telegram-бот для трекинга питания

### Идея

Ручной дневник питания — это то, на что у большинства людей не хватает дисциплины. Решение: **просто фоткаешь тарелку** → бот автоматически распознаёт продукты, считает КБЖУ и записывает в базу.

### Стек и почему именно он

| Компонент | Технология | Альтернативы | Почему этот выбор |
|-----------|------------|-------------|-------------------|
| Оркестратор | **n8n** (self-hosted) | Custom Python server, Make.com, Zapier | No-code + Code-ноды. Быстрая итерация без деплоя. Визуальная отладка. Webhook из коробки |
| AI-распознавание | **GPT-4o Vision** | Claude Vision, Google Gemini, open-source CLIP | Лучшее quality для food recognition. `detail: 'high'` режим. Стабильный JSON output |
| База данных | **Airtable** | PostgreSQL, Supabase, Google Sheets | REST API из коробки, удобный UI для ручного контроля, бесплатный tier до 1000 записей, фильтры |
| Интерфейс | **Telegram Bot API** | WhatsApp, iOS app, Web app | Нулевой friction — фото в чат и готово. Не нужно качать отдельное приложение |

### Архитектура n8n workflow

```
Telegram Webhook (POST /food-tracker)
        │
        ▼
    Code Node (JavaScript, ~200 строк)
        │
        ├── 📸 Фото/документ → скачать → base64 → GPT-4o Vision → JSON → Airtable → ответ
        ├── /start → приветственное сообщение с инструкцией
        ├── /today → Airtable filter по дате → агрегация КБЖУ → сводка дня
        ├── /undo (/delete) → найти последнюю запись → удалить
        ├── /help → помощь
        └── Текст без команды → подсказка отправить фото
```

**Весь бот — один Code-нод в n8n.** Это осознанное решение: для простого бота проще держать всю логику в одном файле, чем размазывать по 15 визуальным нодам с ветвлениями.

### Полный код бота

#### 1. Обработка фото — ядро распознавания

```javascript
// === КОНФИГУРАЦИЯ ===
const BOT_TOKEN = 'YOUR_TELEGRAM_BOT_TOKEN';
const OPENAI_KEY = 'YOUR_OPENAI_API_KEY';
const AIRTABLE_TOKEN = 'YOUR_AIRTABLE_TOKEN';
const AIRTABLE_BASE = 'YOUR_AIRTABLE_BASE_ID';   // e.g. 'applXXXXXXXX'
const AIRTABLE_TABLE = 'Meal Log';
const TG = `https://api.telegram.org/bot${BOT_TOKEN}`;

// Получаем входящий webhook от Telegram
const input = $input.first().json;
const msg = input.message || (input.body && input.body.message);
if (!msg) return [{json:{status:'no_message'}}];

const chatId = msg.chat.id;
const userId = msg.from ? msg.from.id : 0;

// === ХЕЛПЕРЫ ===

async function sendTg(text) {
  await fetch(`${TG}/sendMessage`, {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify({chat_id: chatId, text: text, parse_mode: 'HTML'})
  });
}

// Автоопределение типа приёма пищи по московскому времени
function getMealType() {
  const h = (new Date().getUTCHours() + 3) % 24;
  if (h >= 6 && h < 11) return 'Завтрак';
  if (h >= 11 && h < 16) return 'Обед';
  if (h >= 16 && h < 22) return 'Ужин';
  return 'Перекус';
}
```

#### 2. Распознавание фото еды через GPT-4o Vision

```javascript
if (msg.photo || (msg.document && msg.document.mime_type
    && msg.document.mime_type.startsWith('image/'))) {

  await sendTg('🔍 Анализирую фото...');

  // 1. Получаем file_id — Telegram хранит фото в нескольких размерах,
  //    берём последний (самый большой)
  const fileId = msg.photo
    ? msg.photo[msg.photo.length - 1].file_id
    : msg.document.file_id;

  // 2. Получаем путь к файлу на серверах Telegram
  const fileResp = await (await fetch(`${TG}/getFile?file_id=${fileId}`)).json();
  const filePath = fileResp.result.file_path;

  // 3. Скачиваем бинарь и конвертируем в base64
  //    (GPT-4o Vision принимает base64 inline или URL)
  const photoResp = await fetch(
    `https://api.telegram.org/file/bot${BOT_TOKEN}/${filePath}`
  );
  const b64 = Buffer.from(await photoResp.arrayBuffer()).toString('base64');

  // 4. Отправляем в GPT-4o Vision с системным промптом нутрициолога
  const gptResp = await (await fetch('https://api.openai.com/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${OPENAI_KEY}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      model: 'gpt-4o',
      messages: [
        {
          role: 'system',
          content: `Ты профессиональный нутрициолог. Проанализируй фото еды
и верни ТОЛЬКО валидный JSON без markdown-обёрток:
{
  "items": [
    {
      "name": "Название блюда",
      "weight_g": 150,
      "calories": 200,
      "protein": 15.0,
      "fat": 8.0,
      "carbs": 20.0,
      "sugar": 3.0,
      "fiber": 2.0
    }
  ],
  "total_calories": 200,
  "total_protein": 15.0,
  "total_fat": 8.0,
  "total_carbs": 20.0,
  "meal_description": "Краткое описание на русском"
}
Оценивай вес порции визуально. Если несколько блюд — перечисли каждое. Будь точен.`
        },
        {
          role: 'user',
          content: [
            { type: 'text', text: 'Проанализируй эту еду: назови блюдо, оцени калории и БЖУ.' },
            {
              type: 'image_url',
              image_url: {
                url: `data:image/jpeg;base64,${b64}`,
                detail: 'high'  // <-- важно: 'high' даёт лучшее распознавание мелких продуктов
              }
            }
          ]
        }
      ],
      max_tokens: 1000
    })
  })).json();

  // 5. Парсим ответ GPT — он может вернуть ```json...``` обёртку
  const rawText = gptResp.choices[0].message.content;
  let analysis;
  try {
    const cleaned = rawText.replace(/```json?\n?/g, '').replace(/```/g, '').trim();
    analysis = JSON.parse(cleaned);
  } catch(e) {
    await sendTg('❌ Не удалось распознать еду. Попробуй сфотографировать ближе и чётче.');
    return [{json:{status:'parse_error', raw: rawText}}];
  }

  // 6. Сохраняем в Airtable
  const today = new Date().toISOString().split('T')[0];
  const timeStr = new Date(Date.now() + 3 * 3600000).toISOString().slice(11, 16);
  const mealType = getMealType();

  // Sugar и Fiber суммируются по items, т.к. GPT-4o возвращает их per-item
  const totalSugar = (analysis.items || []).reduce((s, i) => s + (i.sugar || 0), 0);
  const totalFiber = (analysis.items || []).reduce((s, i) => s + (i.fiber || 0), 0);

  // Items_Detail — строка "гречка ~100г, яйца ~100г" для удобства анализа
  const itemsDetail = (analysis.items || [])
    .map(i => `${i.name} (~${i.weight_g}г)`)
    .join(', ');

  await fetch(
    `https://api.airtable.com/v0/${AIRTABLE_BASE}/${encodeURIComponent(AIRTABLE_TABLE)}`,
    {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${AIRTABLE_TOKEN}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        records: [{
          fields: {
            Date: today,
            Meal_Type: mealType,
            Description: analysis.meal_description || '',
            Calories: analysis.total_calories || 0,
            Protein_g: analysis.total_protein || 0,
            Fat_g: analysis.total_fat || 0,
            Carbs_g: analysis.total_carbs || 0,
            Sugar_g: totalSugar,
            Fiber_g: totalFiber,
            Photo_URL: `https://api.telegram.org/file/bot${BOT_TOKEN}/${filePath}`,
            User_ID: userId,
            Confidence: 0.8,   // GPT-4o baseline confidence
            Items_Detail: itemsDetail,
            Time: timeStr
            // GI, GL, Glucose_Impact — заполняются отдельно (см. ниже)
          }
        }]
      })
    }
  );

  // 7. Форматируем красивый ответ
  const itemsList = (analysis.items || [])
    .map(i => `• <b>${i.name}</b> (~${i.weight_g}г) — ${i.calories} ккал`)
    .join('\n');

  const reply =
    `🍽 <b>${analysis.meal_description}</b>\n\n${itemsList}` +
    `\n\n📊 <b>Итого: ${analysis.total_calories} ккал</b>` +
    `\n🥩 Б: ${analysis.total_protein}г | 🧈 Ж: ${analysis.total_fat}г | 🍞 У: ${analysis.total_carbs}г` +
    `\n⏰ ${mealType} ${timeStr} | ✅ Записано`;

  await sendTg(reply);
  return [{json:{status:'photo_ok', calories: analysis.total_calories}}];
}
```

#### 3. Команда /today — дневная сводка

```javascript
if (text === '/today' || text === 'итого' || text === '/итого') {
  const today = new Date().toISOString().split('T')[0];

  // ⚠️ GOTCHA: Airtable filterByFormula
  // Для Date-полей используем IS_SAME, а НЕ простое сравнение {Date}='2026-03-02'
  // Простое сравнение работает для singleLineText, но Date — это другой тип
  const formula = encodeURIComponent(`IS_SAME({Date},"${today}","day")`);

  const resp = await (await fetch(
    `https://api.airtable.com/v0/${AIRTABLE_BASE}/${encodeURIComponent(AIRTABLE_TABLE)}` +
    `?filterByFormula=${formula}`,
    { headers: { 'Authorization': `Bearer ${AIRTABLE_TOKEN}` } }
  )).json();

  const records = resp.records || [];
  if (records.length === 0) {
    await sendTg('📭 За сегодня пока нет записей. Отправь фото еды!');
    return [{json:{status:'no_records'}}];
  }

  // Агрегируем все приёмы пищи за день
  let totalCal = 0, totalP = 0, totalF = 0, totalC = 0;
  let meals = [];
  for (const rec of records) {
    const f = rec.fields;
    totalCal += f.Calories || 0;
    totalP += f.Protein_g || 0;
    totalF += f.Fat_g || 0;
    totalC += f.Carbs_g || 0;
    meals.push(
      `• ${f.Time || ''} ${f.Meal_Type || ''}: ${f.Description || '?'} — ${f.Calories || 0} ккал`
    );
  }

  const summary =
    `📊 <b>Сводка за ${today}</b>\n\n${meals.join('\n')}` +
    `\n\n━━━━━━━━━━━━━━━` +
    `\n🔥 <b>Всего: ${totalCal} ккал</b>` +
    `\n🥩 Белки: ${totalP.toFixed(1)}г` +
    `\n🧈 Жиры: ${totalF.toFixed(1)}г` +
    `\n🍞 Углеводы: ${totalC.toFixed(1)}г` +
    `\n📝 Приёмов пищи: ${records.length}`;

  await sendTg(summary);
}
```

### Airtable API: грабли, на которые наступаешь

| Проблема | Причина | Решение |
|----------|---------|---------|
| `filterByFormula` с `{Field}='value'` возвращает 0 записей | Для `singleLineText` нужен `SEARCH()`, не `=` | `SEARCH('value',{Field})>0` |
| Числовое поле `{User_ID}='123'` — пустой результат | Числа сравниваются без кавычек | `{User_ID}=123` |
| Date-поля не фильтруются через `=` | Airtable хранит даты в ISO-формате | `IS_SAME({Date},"2026-03-02","day")` |
| `AIRTABLE_TABLE` с пробелами ломает URL | Имя таблицы — часть URL | `encodeURIComponent(AIRTABLE_TABLE)` |

### Структура записи в Airtable (17 полей)

| Поле | Тип | Описание | Откуда |
|------|-----|----------|--------|
| Date | Date | YYYY-MM-DD | Автоматически |
| Meal_Type | Single select | Завтрак / Обед / Ужин / Перекус | getMealType() по времени |
| Description | Text | Описание от GPT-4o | AI |
| Calories | Number | Общие калории | AI |
| Protein_g | Number | Белки (г) | AI |
| Fat_g | Number | Жиры (г) | AI |
| Carbs_g | Number | Углеводы (г) | AI |
| Sugar_g | Number | Сахар (г) — **сумма по items** | AI (reduce) |
| Fiber_g | Number | Клетчатка (г) — **сумма по items** | AI (reduce) |
| Photo_URL | URL | Ссылка на фото в Telegram CDN | Telegram API |
| User_ID | Number | Telegram user ID (для мультиюзера) | msg.from.id |
| Confidence | Number | 0.8 для GPT-4o (можно повышать с калибровкой) | Константа |
| Items_Detail | Text | "гречка ~100г, яйца ~100г" | AI items → join |
| Time | Text | HH:MM (московское время) | UTC+3 |
| GI | Number | Гликемический индекс (0-100) | Вручную / отдельный GPT-запрос |
| GL | Number | Гликемическая нагрузка = GI × Carbs / 100 | Расчётное |
| Glucose_Impact | Single select | Low / Medium / High | По GL |

### GI/GL: откуда берутся?

В текущей версии GI/GL заполняются **вручную или полуавтоматически** через отдельный GPT-запрос. Автоматический расчёт GI — ненадёжная штука:

1. Табличный GI — среднее по популяции, персональный может отличаться на 30-50%
2. Комбинация продуктов меняет GI (жир + клетчатка замедляют всасывание)
3. Как показал наш анализ, **персональный GI, рассчитанный из реальной кривой CGM** — гораздо ценнее табличного

### Мультиюзер

Два пользователя — два бота, две таблицы Airtable на одной базе:

| Пользователь | Бот | Таблица | n8n workflow |
|-------------|-----|---------|-------------|
| Основной | @bot_1 | Meal Log | workflow_1 |
| Второй | @bot_2 | Meal Log - User2 | workflow_2 |

Это позволяет **сравнивать реакции разных людей** на одну и ту же еду — один из самых интересных инсайтов (подробнее в разделе "Инсайты").

### n8n: деплой и настройка webhook

```bash
# 1. Установить n8n (self-hosted, Docker или npm)
docker run -d --name n8n -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n

# 2. Или через npm
npm install n8n -g && n8n start

# 3. Создать workflow с Webhook-нодой:
#    - HTTP Method: POST
#    - Path: food-tracker
#    - Response Mode: "On Received" (Telegram ждёт 200 OK быстро)

# 4. Добавить Code-ноду (JavaScript) — вставить код бота

# 5. Настроить Telegram webhook:
curl "https://api.telegram.org/bot${BOT_TOKEN}/setWebhook?url=https://your-n8n.example.com/webhook/food-tracker"

# 6. Проверить
curl "https://api.telegram.org/bot${BOT_TOKEN}/getWebhookInfo"
```

**Важно:** n8n webhook path — это `POST /webhook/food-tracker`, не просто `/food-tracker`.

**Настройки workflow (settings в JSON):**
```json
{
  "saveExecutionProgress": true,
  "saveManualExecutions": true,
  "saveDataErrorExecution": "all",
  "saveDataSuccessExecution": "all",
  "executionTimeout": 3600,
  "timezone": "Europe/Moscow"
}
```

---

## Слой 2: Apple Watch (Wearable данные)

### Экспорт

Приложение **Health Auto Export** (iOS, App Store) — автоматический экспорт данных Apple Health в JSON. Можно настроить:
- Экспорт по расписанию (ежедневно в iCloud)
- REST API endpoint (для автоматизации через n8n)
- Ручной экспорт за конкретный день

### Формат JSON (реальный пример)

```json
{
  "data": {
    "metrics": [
      {
        "name": "heart_rate",
        "units": "count/min",
        "data": [{
          "date": "2026-03-02 00:00:00 +0300",
          "qty": 65,
          "Avg": 72,
          "Max": 120,
          "Min": 52
        }]
      },
      {
        "name": "heart_rate_variability",
        "units": "ms",
        "data": [{ "qty": 28.6 }]
      },
      {
        "name": "resting_heart_rate",
        "units": "count/min",
        "data": [{ "qty": 62 }]
      },
      {
        "name": "blood_oxygen_saturation",
        "units": "%",
        "data": [{ "qty": 97 }]
      },
      {
        "name": "step_count",
        "units": "count",
        "data": [{ "qty": 8500, "source": "Alexey's Apple Watch" }]
      },
      {
        "name": "active_energy",
        "units": "kJ",
        "data": [{ "qty": 1382.6 }]
      },
      {
        "name": "walking_running_distance",
        "units": "km",
        "data": [{ "qty": 5.8 }]
      },
      {
        "name": "walking_speed",
        "units": "km/hr",
        "data": [{ "qty": 4.2 }]
      },
      {
        "name": "walking_heart_rate_average",
        "units": "count/min",
        "data": [{ "qty": 95 }]
      }
    ],
    "workouts": [
      {
        "name": "Outdoor Walk",
        "start": "2026-03-02 08:56:19 +0300",
        "end": "2026-03-02 09:16:56 +0300",
        "duration": 1236.7,
        "isIndoor": false,
        "location": "Outdoor",
        "distance": { "qty": 1.27, "units": "km" },
        "speed": { "qty": 3.7, "units": "km/hr" },
        "elevationUp": { "qty": 0.77, "units": "m" },
        "activeEnergyBurned": { "qty": 295.2, "units": "kJ" },
        "intensity": { "qty": 3.13, "units": "kcal/hr·kg" }
      }
    ],
    "stateOfMind": [
      {
        "labels": ["frustrated"],
        "valence": -0.52,
        "valenceClassification": "unpleasant",
        "associations": ["money"],
        "kind": "momentary_emotion",
        "start": "2026-03-02T11:25:03Z",
        "end": "2026-03-02T11:25:03Z"
      }
    ]
  }
}
```

### Какие метрики критичны для метаболического анализа и почему

| Метрика | Как используется | Биохимический механизм |
|---------|-----------------|----------------------|
| **HRV (SDNN)** | <30 мс → пометка "стрессовый день" | Низкий HRV = симпатическая доминанта → кортизол → печень выбрасывает гликоген → ↑глюкоза + ↓чувствительность к инсулину |
| **Resting HR** | >72 bpm + HRV <30 = подтверждённый стресс | Хронический стресс/недосып → повышенный базальный кортизол → системная инсулинорезистентность |
| **Steps + Workouts** | Прогулка привязывается к ближайшему приёму пищи (окно 2ч) | Мышечное сокращение → GLUT4-транспортёры → глюкоза в мышцы **без инсулина** |
| **SpO2** | <95% во сне → пометка "возможное апноэ" | Апноэ → фрагментация сна → ↑утренний кортизол → dawn phenomenon |
| **State of Mind** | Временна́я метка стресса → проверка глюкозы ±30 мин | Стресс → кортизол → печень расщепляет гликоген → глюкоза растёт **без еды** |
| **Walking HR Avg** | Расчёт зоны нагрузки: Walking HR / (220 − возраст) | Аэробная зона (60-70% HRmax) — оптимальная для утилизации глюкозы |

### Парсинг в Python

```python
def load_watch(filepath):
    with open(filepath) as f:
        return json.load(f).get('data', {})

# Извлечение метрик из вложенной структуры
watch = load_watch('HealthAutoExport-2026-03-02.json')
met = {m['name']: m['data'][0] for m in watch.get('metrics', []) if m.get('data')}

# Доступ к конкретным метрикам
steps = met.get('step_count', {}).get('qty', 0)
hrv = met.get('heart_rate_variability', {}).get('qty', 0)
rhr = met.get('resting_heart_rate', {}).get('qty', 0)
spo2 = met.get('blood_oxygen_saturation', {}).get('qty', 0)

# Тренировки
workouts = watch.get('workouts', [])

# Эмоции / стресс
stress = watch.get('stateOfMind', [])
```

**⚠️ Gotcha с таймзонами:** Workouts приходят в формате `"2026-03-02 08:56:19 +0300"`, а State of Mind — в ISO UTC `"2026-03-02T11:25:03Z"`. При парсинге нужно приводить к одной зоне:

```python
# Workout time (уже с offset)
ws = datetime.strptime(w['start'], '%Y-%m-%d %H:%M:%S %z').replace(tzinfo=None)

# State of Mind (UTC → Moscow +3)
st = datetime.fromisoformat(s['start'].replace('Z', '+00:00')).replace(tzinfo=None)
st += timedelta(hours=3)  # UTC → MSK
```

---

## Слой 3: CGM (Непрерывный мониторинг глюкозы)

### Как работает CGM-сенсор

Датчик клеится на заднюю поверхность плеча. Тонкая игла-нить (5-7 мм) вводится в подкожную клетчатку и замеряет глюкозу в **интерстициальной (межклеточной) жидкости** — не в крови.

- **Частота замеров:** каждые 5 минут
- **Длительность сенсора:** 14-16 дней (зависит от модели)
- **Единицы:** ммоль/л (Россия, Европа) или мг/дл (США). 1 ммоль/л = 18.018 мг/дл
- **~288 замеров в сутки**, ~4600 за весь цикл

### CGM ≠ глюкометр: критически важный нюанс

CGM измеряет глюкозу в интерстиции, а не в крови. Это влияет на интерпретацию:

| Фактор | Влияние | Как учитывать |
|--------|---------|---------------|
| **Лаг 5-15 мин** | Пик на графике CGM наступает позже реального | Time-to-peak корректировать на лаг |
| **Разница ±0.5-1.0** | CGM может показывать выше/ниже венозной крови | Не ставить диагнозы по абсолютным значениям |
| **Обезвоживание** | При дефиците воды CGM завышает | Учитывать потребление воды |
| **Калибровка** | CGM не калиброван к конкретному человеку | Анализировать паттерны и тренды, не абсолюты |

### Формат данных (Excel)

Лист `Результаты мониторинга`:

| Дата и время | Результат, ммоль/л |
|-------------|-------------------|
| 01.03.2026 19:42 | 5.2 |
| 01.03.2026 19:47 | 5.3 |
| 01.03.2026 19:52 | 5.5 |
| ... | ... |

### Парсинг CGM в Python

```python
import openpyxl
from datetime import datetime

def load_cgm(filepath):
    """
    Загружает данные CGM из Excel.
    Формат: лист "Результаты мониторинга", столбцы [Дата время | Глюкоза].
    Дата в формате DD.MM.YYYY HH:MM, глюкоза может иметь запятую как десятичный разделитель.
    """
    wb = openpyxl.load_workbook(filepath, data_only=True)
    ws = wb['Результаты мониторинга']
    data = []
    for row in ws.iter_rows(min_row=2, values_only=True):
        if row[0] and row[1]:
            time = datetime.strptime(row[0].strip(), '%d.%m.%Y %H:%M')
            glucose = float(str(row[1]).replace(',', '.'))
            data.append((time, glucose))
    return sorted(data)  # сортировка по времени — на случай если Excel неупорядочен
```

---

## Слой 4: Аналитический движок (Python)

### Зависимости

```
pip install openpyxl matplotlib reportlab
```

Всего 3 внешние библиотеки. Остальное — стандартная библиотека Python: `json`, `csv`, `io`, `statistics`, `datetime`.

### 4.1. Гликемические метрики дня

Для каждого дня рассчитываем 8 метрик:

```python
import statistics

def compute_daily_metrics(cgm_day):
    """cgm_day — список (datetime, glucose) за один день."""
    vals = [g for _, g in cgm_day]
    mean_g = statistics.mean(vals)
    sd_g = statistics.stdev(vals)

    return {
        # Time in Range — % замеров в целевом диапазоне 3.9-7.8
        'tir': sum(1 for v in vals if 3.9 <= v <= 7.8) / len(vals) * 100,

        # Time Below Range — гипогликемия
        'tbr': sum(1 for v in vals if v < 3.9) / len(vals) * 100,

        # Time Above Range — гипергликемия
        'tar': sum(1 for v in vals if v > 7.8) / len(vals) * 100,

        'mean': mean_g,
        'sd': sd_g,

        # Coefficient of Variation — показатель стабильности
        # <24% = отлично, <33% = хорошо, >33% = нестабильно
        'cv': sd_g / mean_g * 100,

        # Glucose Management Indicator — приблизительный аналог HbA1c
        # Формула: 3.31 + 0.02392 × Mean(мг/дл)
        # Конвертация: ммоль/л × 18.018 = мг/дл
        'gmi': 3.31 + 0.02392 * (mean_g * 18.018),

        # Min / Max
        'min': min(vals),
        'max': max(vals),
    }
```

### Целевые значения (для не-диабетика)

| Метрика | Отлично | Хорошо | Плохо | Почему важно |
|---------|---------|--------|-------|-------------|
| **TIR** (3.9-7.8) | >85% | >70% | <70% | Основной показатель "здоровья" гликемического профиля |
| **TBR** (<3.9) | <1% | <4% | >4% | Гипогликемия опасна, особенно ночная бессимптомная |
| **TAR** (>7.8) | <5% | <25% | >25% | Хронические пики повреждают сосуды |
| **CV** | <24% | <33% | >33% | Вариабельность хуже стабильно высокой глюкозы |
| **SD** | <1.0 | <1.4 | >1.4 | То же, что CV, но в абсолютных единицах |
| **GMI** | <5.7% | <6.4% | >6.4% | Аналог HbA1c — долгосрочный маркер |

### 4.2. Анализ постпрандиального отклика (реакция на еду)

Ядро аналитики. Для каждого приёма пищи рассчитываем 8 метрик:

```python
def meal_response(cgm_data, meal_time):
    """
    Рассчитывает профиль гликемического отклика на приём пищи.

    Аргументы:
        cgm_data: полный список [(datetime, glucose), ...]
        meal_time: datetime — момент приёма пищи

    Возвращает dict с метриками или None если данных недостаточно.
    """

    # 1. BASELINE: среднее глюкозы за 15 мин ДО еды (3 точки по 5 мин)
    #    Почему 15 мин: это достаточно для стабильного среднего,
    #    но не захватывает эффект предыдущей еды
    pre = [g for t, g in cgm_data if 0 < (meal_time - t).total_seconds() <= 900]
    if not pre:
        # Fallback: ближайшая точка ±5 мин
        pre = [g for t, g in cgm_data if abs((meal_time - t).total_seconds()) <= 300]
    if not pre:
        return None
    baseline = statistics.mean(pre)

    # 2. PEAK: максимум в окне 15-90 мин после еды
    #    Почему 15 мин offset: CGM-лаг + время на переваривание
    #    Почему 90 мин: большинство пиков укладываются в это окно
    window = [(t, g) for t, g in cgm_data
              if 900 <= (t - meal_time).total_seconds() <= 5400]
    if not window:
        # Fallback: расширяем до 2 часов
        window = [(t, g) for t, g in cgm_data
                  if 0 < (t - meal_time).total_seconds() <= 7200]
    if not window:
        return None
    peak_time, peak_value = max(window, key=lambda x: x[1])

    # 3. DELTA (подъём): разница пик - baseline
    #    >2.2 ммоль/л = чрезмерный спайк (критерий Крафта)
    rise = peak_value - baseline

    # 4. TIME-TO-PEAK: сколько минут от еды до пика
    #    <30 мин = быстрые углеводы (сок, кола, белый хлеб)
    #    >60 мин = медленные углеводы или жировой буфер
    time_to_peak = (peak_time - meal_time).total_seconds() / 60

    # 5. СКОРОСТЬ ПОДЪЁМА: макс. прирост между соседними 5-мин точками
    #    >0.5 ммоль/л за 5 мин = резкий всплеск инсулинового ответа
    post = sorted([(t, g) for t, g in cgm_data
                   if 0 <= (t - meal_time).total_seconds() <= 5400])
    max_speed = max(
        (post[i][1] - post[i-1][1] for i in range(1, len(post))),
        default=0
    )

    # 6. ВРЕМЯ ВОССТАНОВЛЕНИЯ: возврат к baseline ± 0.3 ммоль/л
    #    >120 мин = нарушенная утилизация глюкозы
    recovery = None
    for t, g in cgm_data:
        if (t - peak_time).total_seconds() > 0 and abs(g - baseline) <= 0.3:
            recovery = (t - meal_time).total_seconds() / 60
            break

    # 7. ПРОВЕРКА ПОЛНОТЫ: есть ли данные через 2+ часа после еды?
    #    Если нет — пик мог быть выше, помечаем
    complete = any((t - meal_time).total_seconds() >= 7200 for t, _ in cgm_data)

    return {
        'base': baseline,
        'peak': peak_value,
        'peak_t': peak_time,
        'rise': rise,           # дельта
        'mins': time_to_peak,   # минут до пика
        'speed': max_speed,     # ммоль/л за 5 мин
        'rec': recovery,        # минут до восстановления (или None)
        'complete': complete     # есть ли данные за 2+ часа
    }
```

### 4.3. Ночной анализ

```python
def analyze_night(cgm_day, meals):
    """
    Анализирует ночной профиль: гипо, dawn phenomenon, fasting glucose.
    Возвращает dict с метриками и текстовыми выводами.
    """
    night = [r for r in cgm_day if 0 <= r[0].hour < 6]
    n_vals = [r[1] for r in night] if night else []

    result = {
        'nadir': min(n_vals) if n_vals else None,
        'nadir_time': min(night, key=lambda r: r[1])[0] if night else None,
        'hypo_count': sum(1 for v in n_vals if v < 3.9),
        'night_cv': (statistics.stdev(n_vals) / statistics.mean(n_vals) * 100
                     if len(n_vals) > 1 else 0),
        'insights': []
    }

    # Dawn phenomenon: подъём 04:00-07:00 без еды
    dawn_pts = [r for r in cgm_day if 4 <= r[0].hour < 7]
    if len(dawn_pts) > 10:
        dawn_min = min(r[1] for r in dawn_pts[:10])
        dawn_end = dawn_pts[-1][1]
        result['dawn_delta'] = dawn_end - dawn_min
        # >0.8 ммоль/л = значимый dawn phenomenon
    else:
        result['dawn_delta'] = 0

    # Fasting glucose: значение перед первым приёмом пищи
    fasting_pts = [r for r in cgm_day if 7 <= r[0].hour < 8]
    result['fasting'] = fasting_pts[-1][1] if fasting_pts else None

    # === ЛОГИКА ВЫВОДОВ ===

    # 1. Ночная гипогликемия
    if result['hypo_count'] > 0:
        result['insights'].append({
            'type': 'hypo',
            'severity': 'high',
            'text': f'Глюкоза падала до {result["nadir"]:.1f} ммоль/л '
                    f'({result["hypo_count"]} замеров ниже 3.9)'
        })

        # Проверяем алкоголь — главная причина ночной гипо у здоровых людей
        alcohol_keywords = ['пиво', 'вино', 'эль', 'водк', 'коньяк', 'виски',
                           'ром', 'джин', 'текил', 'шампанск', 'пр осекко']
        had_alcohol = any(
            kw in (m.get('items') or '').lower()
            for m in meals for kw in alcohol_keywords
        )

        if had_alcohol:
            result['insights'].append({
                'type': 'alcohol_hypo',
                'severity': 'high',
                'text': 'Вечерний алкоголь — наиболее вероятная причина. '
                        'Этанол блокирует печёночный глюконеогенез через сдвиг '
                        'NAD+/NADH баланса. Эффект через 6-12 часов.'
            })

    # 2. Dawn phenomenon
    if result['dawn_delta'] > 0.8:
        explanation = ('Усилен компенсацией ночной гипогликемии'
                      if result['hypo_count'] > 0 else
                      'Нормальный кортизоловый выброс')
        result['insights'].append({
            'type': 'dawn',
            'severity': 'medium',
            'text': f'Dawn phenomenon: +{result["dawn_delta"]:.1f} ммоль/л '
                    f'(04:00-07:00). {explanation}.'
        })

    # 3. Fasting glucose
    if result['fasting'] and result['fasting'] > 5.6:
        if result['hypo_count'] > 0:
            note = ('Контр-регуляторный ответ на ночную гипо + лаг CGM, '
                    'не инсулинорезистентность')
        else:
            note = 'Стоит мониторить на протяжении 16 дней'
        result['insights'].append({
            'type': 'fasting',
            'severity': 'low',
            'text': f'Fasting glucose: {result["fasting"]:.1f} ммоль/л. {note}.'
        })

    # 4. Ночная вариабельность
    if result['night_cv'] > 20:
        result['insights'].append({
            'type': 'night_cv',
            'severity': 'medium',
            'text': f'Ночная CV = {result["night_cv"]:.0f}% (норма <15-20%). '
                    'Высокая вариабельность без еды = дисрегуляция '
                    '(алкоголь, стресс, нарушения сна).'
        })

    return result
```

### 4.4. Перекрёстные корреляции

#### Прогулка vs. без прогулки (нормализация на грамм углеводов)

```python
def analyze_walk_effect(responses, workouts):
    """
    Сравнивает гликемический отклик на приёмы пищи с прогулкой и без.
    Ключ: нормализация на грамм углеводов для корректного сравнения.
    """
    # 1. Найти приёмы пищи, после которых была прогулка (в окне 2 часа)
    walked_meals = []
    for w in workouts:
        try:
            ws = datetime.strptime(w['start'], '%Y-%m-%d %H:%M:%S %z').replace(tzinfo=None)
            for meal, resp in responses:
                if resp and 0 < (ws - meal['time']).total_seconds() < 7200:
                    walked_meals.append((meal, resp, w))
        except:
            pass

    # 2. Приёмы без прогулки (только с углеводами >10г — иначе не с чем сравнивать)
    no_walk = [(m, r) for m, r in responses
               if r and m not in [wm[0] for wm in walked_meals] and m['carbs'] > 10]

    if not walked_meals or not no_walk:
        return None

    wm, wr, w = walked_meals[0]  # первый walked meal
    nm, nr = no_walk[-1]          # последний no-walk meal (обычно обед)

    dist = w.get('distance', {}).get('qty', 0)
    dur = w.get('duration', 0) / 60

    # 3. Нормализация: подъём на 100г углеводов
    #    Без этого сравнение некорректно — обед может иметь 2x больше углеводов
    walked_rise_per_100g = wr['rise'] / wm['carbs'] * 100
    nowalk_rise_per_100g = nr['rise'] / nm['carbs'] * 100

    return {
        'walked': {'meal': wm, 'response': wr, 'workout': w,
                   'rise_per_100g': walked_rise_per_100g},
        'no_walk': {'meal': nm, 'response': nr,
                    'rise_per_100g': nowalk_rise_per_100g},
        'walk_dist': dist,
        'walk_duration': dur,
        'reduction_pct': (nowalk_rise_per_100g - walked_rise_per_100g)
                         / nowalk_rise_per_100g * 100
    }
```

#### Стресс → Глюкоза (без еды)

```python
def analyze_stress_glucose(stress_events, cgm_day):
    """
    Для каждого стресс-события (State of Mind) проверяем:
    как изменилась глюкоза за 30 мин до/после.
    """
    results = []
    for s in stress_events:
        labels = ', '.join(s.get('labels', []))
        valence = s.get('valence', 0)

        # Парсим время (UTC → Moscow +3)
        st = datetime.fromisoformat(
            s['start'].replace('Z', '+00:00')
        ).replace(tzinfo=None) + timedelta(hours=3)

        # Ближайшая точка глюкозы
        closest = min(cgm_day, key=lambda r: abs((r[0] - st).total_seconds()))

        # Тренд за 30 мин до стресса
        prev_readings = [g for t, g in cgm_day
                        if 0 < (st - t).total_seconds() <= 1800]
        prev_mean = statistics.mean(prev_readings) if prev_readings else closest[1]
        direction = closest[1] - prev_mean

        results.append({
            'time': st,
            'labels': labels,
            'valence': valence,
            'glucose': closest[1],
            'direction': direction,  # + = росла, - = падала
            # Если глюкоза быстро падала (<-0.5) — это может ВЫЗВАТЬ
            # раздражительность (мозг = 25% потребления глюкозы)
            'glucose_caused_stress': direction < -0.5,
        })
    return results
```

#### Алкоголь: немедленный vs. отложенный эффект

```python
def analyze_alcohol_effect(meals, cgm_data, night_nadir, night_nadir_time):
    """
    Находит алкогольные приёмы пищи и анализирует два эффекта:
    1. Немедленный (GI пива = 100, но реальный подъём ≈ 0)
    2. Отложенный (6-12 ч позже → ночная гипогликемия)
    """
    alcohol_keywords = ['пиво', 'вино', 'эль', 'водк', 'коньяк', 'виски']
    alc_meals = [m for m in meals
                 if any(kw in (m.get('items') or '').lower()
                        for kw in alcohol_keywords)]

    if not alc_meals or not night_nadir:
        return None

    am = alc_meals[0]
    immediate = meal_response(cgm_data, am['time'])

    if not immediate:
        return None

    # Задержка между выпивкой и ночным минимумом
    delay_hours = ((night_nadir_time - am['time']).total_seconds() / 3600
                   if night_nadir_time else 0)

    return {
        'alcohol_meal': am,
        'immediate_rise': immediate['rise'],   # обычно ≈ 0
        'delayed_nadir': night_nadir,           # обычно 3.0-3.5
        'delay_hours': delay_hours,             # обычно 8-10 часов
        # Механизм в тексте отчёта:
        # Этанол → NAD+ конвертируется в NADH →
        # печень не может провести глюконеогенез →
        # во сне контр-регуляторные механизмы снижены →
        # глюкоза падает без сопротивления
    }
```

### 4.5. Эвристики глубокого анализа per-meal

Для каждого приёма пищи скрипт проверяет 6 условий и генерирует нетривиальные инсайты:

```python
def analyze_meal_deep(meal, response):
    """
    6 эвристик для генерации инсайтов по каждому приёму пищи.
    Возвращает список текстовых блоков.
    """
    insights = []
    rise = response['rise']
    speed = response['speed']

    # 1. КОФЕ-ЭФФЕКТ: подъём без углеводов
    if meal['carbs'] == 0 and rise > 0.5:
        insights.append(
            f'Подъём без углеводов: 0г углеводов, но глюкоза +{rise:.1f}. '
            f'Кофеин → кортизол → печень расщепляет гликоген → свободная глюкоза. '
            f'Гликемический эффект эквивалентен ~{rise * 10:.0f}г чистой глюкозы.'
        )

    # 2. ЖИДКИЙ САХАР: экстремальная скорость подъёма
    if meal['sugar'] > 20 and speed > 1.0:
        insights.append(
            f'Жидкий сахар ({meal["sugar"]:.0f}г) — главный драйвер. '
            f'Скорость подъёма {speed:.1f} ммоль/л за 5 мин '
            f'(в {speed / 0.5:.1f}x быстрее нормы). '
            f'Жидкие углеводы всасываются мгновенно, минуя замедление в желудке. '
            f'Без жидкого сахара пик снизился бы на ~{meal["sugar"] * 0.04:.1f} ммоль/л.'
        )

    # 3. ЖИРОВОЙ БУФЕР: жир замедляет пик
    if meal['fat'] > 15 and meal['carbs'] > 20 and response['mins'] > 50:
        fiber_ratio = meal['fiber'] / meal['carbs'] * 100 if meal['carbs'] > 0 else 0
        insights.append(
            f'Жир ({meal["fat"]:.0f}г) + белок ({meal["protein"]:.0f}г) замедлили пик: '
            f'{response["mins"]:.0f} мин вместо типичных 30-40. '
            f'Жир замедляет опорожнение желудка (gastric emptying), '
            f'растягивая поступление глюкозы. '
            f'Fiber/Carbs = {fiber_ratio:.0f}% — '
            f'{"хороший показатель" if fiber_ratio > 10 else "клетчатки маловато"}.'
        )

    # 4. ПАРАДОКС ВЫСОКОГО GI: табличный GI высок, а подъём ≈ 0
    if rise < 0 and meal['gi'] > 50:
        insights.append(
            f'Парадокс: табличный GI={meal["gi"]:.0f}, но реальный подъём {rise:.1f}. '
            f'Baseline уже был высоким ({response["base"]:.1f}) — организм был '
            f'в фазе снижения от предыдущей еды. Малое количество углеводов '
            f'({meal["carbs"]:.0f}г) не преодолело этот тренд.'
        )

    # 5. ПЕРСОНАЛЬНЫЙ GI: сравнение с табличным
    if meal['gl'] > 0 and rise > 0:
        predicted_rise = meal['gl'] * 0.08  # грубая эмпирическая оценка
        if predicted_rise > 0.1:
            ratio = rise / predicted_rise
            if ratio < 0.6:
                insights.append(
                    f'Персональный ответ лучше табличного: по GL={meal["gl"]:.1f} '
                    f'ожидался подъём ~{predicted_rise:.1f}, а реальный — {rise:.1f} '
                    f'({ratio:.0%}). Причина: '
                    f'{"жировой/белковый буфер" if meal["fat"] > 15 else "индивидуальная толерантность"}.'
                )
            elif ratio > 1.5:
                insights.append(
                    f'Персональный ответ хуже табличного: по GL={meal["gl"]:.1f} '
                    f'ожидался ~{predicted_rise:.1f}, реальный — {rise:.1f} '
                    f'({ratio:.0%}). Этот продукт вызывает более сильную реакцию.'
                )

    # 6. СКОРОСТЬ ПОДЪЁМА: классификация
    speed_label = ('экстремальная' if speed > 1.5 else
                   'высокая' if speed > 0.8 else
                   'умеренная' if speed > 0.5 else 'низкая')
    # (используется в метрической строке, не как отдельный инсайт)

    return insights
```

### 4.6. Рекомендательный движок

5 правил с приоритизацией. Каждая рекомендация привязана к конкретным данным текущего дня — не "ешьте меньше сахара", а "убрать колу из обеда снизит пик на ~1.5 ммоль/л".

```python
def generate_recommendations(responses, walked_meals, hypo_count, alc_meals):
    """
    Генерирует приоритизированные рекомендации на основе данных дня.
    Каждая рекомендация: (цвет, приоритет, заголовок, текст).
    """
    recs = []

    # ПРАВИЛО 1: Ночная гипо + алкоголь → перекус перед сном [ВЫСОКИЙ]
    if hypo_count > 0 and alc_meals:
        recs.append(('red', 'Высокий',
            'Перекус перед сном после алкоголя',
            '20-30г медленных углеводов (овсянка, цельнозерновой хлеб с маслом) '
            'перед сном. Это создаёт запас глюкозы, который печень будет '
            'расходовать пока этанол блокирует синтез новой.'))

    # ПРАВИЛО 2: Экстремальная скорость подъёма + жидкий сахар → убрать [СРЕДНИЙ]
    fast_meals = [(m, r) for m, r in responses if r and r['speed'] > 1.0]
    if fast_meals:
        fm, fr = max(fast_meals, key=lambda x: x[1]['speed'])
        sugar_items = [x for x in ['кола', 'сок', 'сахар']
                      if x in (fm.get('items') or '').lower()]
        if sugar_items:
            recs.append(('yellow', 'Средний',
                f'Убрать {", ".join(sugar_items)} из обеда',
                f'Скорость подъёма {fr["speed"]:.1f}/5мин — экстремальная. '
                f'Жидкий сахар ({fm["sugar"]:.0f}г) всасывается мгновенно. '
                f'Без него GL упадёт с {fm["gl"]:.1f} до '
                f'~{fm["gl"] - fm["sugar"] * fm["gi"] / 100:.0f}, '
                f'пик снизится на 1.0-1.5 ммоль/л.'))

    # ПРАВИЛО 3: Была прогулка → рекомендовать после каждого приёма [СРЕДНИЙ]
    if walked_meals:
        recs.append(('blue', 'Средний',
            '15-20 минут ходьбы после каждого приёма пищи',
            'Данные сегодня: прогулка после завтрака сгладила пик и ускорила '
            'восстановление. Обед без прогулки — пик не восстановился. '
            'Не нужен спортзал: 15 мин ходьбы в любом темпе. '
            'Механизм: GLUT4-транспортёры в мышцах.'))

    # ПРАВИЛО 4: Кофе дал подъём → пить с едой [СРЕДНИЙ]
    coffee_spike = any(m['carbs'] == 0 and r and r['rise'] > 0.5
                      for m, r in responses)
    if coffee_spike:
        recs.append(('yellow', 'Средний',
            'Пить кофе с едой, а не отдельно',
            'Чёрный кофе натощак/отдельно вызывает кортизоловый выброс → '
            'сахар растёт без углеводов. Если пить кофе вместе с завтраком — '
            'эффект кофеина "прячется" внутри пищевого пика.'))

    # ПРАВИЛО 5: Всегда — что добавить в мониторинг [НИЗКИЙ]
    recs.append(('grey', 'Мониторинг',
        'Что добавить для более глубокого анализа за 16 дней',
        'Время сна/пробуждения (Apple Watch Sleep). '
        'Алкоголь в граммах (тип + объём + крепость). '
        'Потребление воды (обезвоживание завышает CGM). '
        'State of Mind в Apple Watch — чаще (3-4 раза в день).'))

    return recs
```

---

## Слой 5: Визуализация — графики matplotlib

4 типа графиков, каждый рендерится в PNG (170-180 dpi) → BytesIO → вставляется в PDF.

### 5.1. 24-часовой таймлайн глюкозы

Главный график: кривая глюкозы за сутки с аннотациями еды, прогулок и стресса.

```python
def chart_timeline(cgm, meals, workouts, stress):
    fig, ax = plt.subplots(figsize=(7.5, 3.2), dpi=180)
    fig.patch.set_facecolor('white')
    ax.set_facecolor('white')
    ts = [r[0] for r in cgm]
    vs = [r[1] for r in cgm]

    # --- Зоны: красная (<3.9), зелёная (3.9-7.8), жёлтая (>7.8) ---
    ax.axhspan(0, 3.9, alpha=0.05, color='#E74C3C')
    ax.axhspan(3.9, 7.8, alpha=0.03, color='#27AE60')
    ax.axhspan(7.8, 12, alpha=0.05, color='#F39C12')
    ax.axhline(3.9, color='#E74C3C', lw=0.5, ls='--', alpha=0.35)
    ax.axhline(7.8, color='#F39C12', lw=0.5, ls='--', alpha=0.35)

    # --- Кривая глюкозы ---
    ax.plot(ts, vs, color='#E74C3C', lw=1.8, alpha=0.85, zorder=3)
    ax.fill_between(ts, vs, min(vs) - 0.5, alpha=0.05, color='#E74C3C')

    # --- Аннотации еды ---
    # Цвет по типу приёма пищи
    meal_colors = {
        'Завтрак': '#27AE60',  # зелёный
        'Обед': '#3498DB',     # синий
        'Ужин': '#8E44AD',     # фиолетовый
        'Перекус': '#F39C12',  # жёлтый
    }
    for m in meals:
        mt = m['time']
        if not (ts[0] <= mt <= ts[-1]):
            continue
        color = meal_colors.get(m['type'], '#95A5A6')

        # Находим ближайшую точку CGM для позиционирования стрелки
        closest = min(cgm, key=lambda r: abs((r[0] - mt).total_seconds()))

        # Вертикальная линия в момент еды
        ax.axvline(mt, color=color, lw=0.6, ls=':', alpha=0.35)

        # Подпись с названием и углеводами
        name = m['items'][:30] if m['items'] else m['type']
        label = f"{name}\n{m['carbs']:.0f}г угл." if m['carbs'] > 0 else name

        ax.annotate(label, xy=(mt, closest[1]),
                   xytext=(0, 18), textcoords='offset points',
                   fontsize=5, color=color, fontweight='bold', ha='center',
                   bbox=dict(boxstyle='round,pad=0.25', fc='white',
                            ec=color, alpha=0.9, lw=0.7),
                   arrowprops=dict(arrowstyle='->', color=color, lw=0.6),
                   zorder=5)

    # --- Прогулки как голубые полосы ---
    for w in workouts:
        try:
            ws = datetime.strptime(w['start'], '%Y-%m-%d %H:%M:%S %z').replace(tzinfo=None)
            we = datetime.strptime(w['end'], '%Y-%m-%d %H:%M:%S %z').replace(tzinfo=None)
            if ts[0] <= ws <= ts[-1]:
                ax.axvspan(ws, we, alpha=0.08, color='#3498DB')
                dist = w.get('distance', {}).get('qty', 0)
                ax.text(ws + (we - ws) / 2, max(vs) + 0.1,
                       f'Прогулка {dist:.1f}км',
                       fontsize=5, color='#3498DB', fontweight='bold', ha='center',
                       bbox=dict(boxstyle='round,pad=0.2', fc='#EBF5FB',
                                ec='#3498DB', alpha=0.8, lw=0.4))
        except:
            pass

    # --- Стресс-маркеры из State of Mind ---
    for s in stress:
        try:
            st = (datetime.fromisoformat(s['start'].replace('Z', '+00:00'))
                  .replace(tzinfo=None) + timedelta(hours=3))
            if ts[0] <= st <= ts[-1]:
                closest = min(cgm, key=lambda r: abs((r[0] - st).total_seconds()))
                ax.annotate(
                    f'Стресс: {", ".join(s.get("labels", []))}',
                    xy=(st, closest[1]),
                    xytext=(0, -18), textcoords='offset points',
                    fontsize=5, color='#E74C3C', ha='center', style='italic',
                    bbox=dict(boxstyle='round,pad=0.2', fc='#FDEDEC',
                             ec='#E74C3C', alpha=0.8, lw=0.4),
                    arrowprops=dict(arrowstyle='->', color='#E74C3C', lw=0.4),
                    zorder=5)
        except:
            pass

    # --- Оформление ---
    ax.xaxis.set_major_formatter(mdates.DateFormatter('%H:%M'))
    ax.xaxis.set_major_locator(mdates.HourLocator(interval=2))
    ax.set_ylim(min(vs) - 0.5, max(vs) + 0.8)
    ax.set_ylabel('ммоль/л', fontsize=7, color='#95A5A6')
    ax.tick_params(labelsize=6, colors='#95A5A6')
    for spine in ['top', 'right']:
        ax.spines[spine].set_visible(False)
    for spine in ['left', 'bottom']:
        ax.spines[spine].set_color('#D5D8DC')
    ax.grid(axis='y', alpha=0.12)
    plt.tight_layout(pad=0.4)

    # Рендер в память (не на диск)
    buf = BytesIO()
    fig.savefig(buf, format='png', dpi=180, bbox_inches='tight', facecolor='white')
    plt.close()
    buf.seek(0)
    return buf
```

### 5.2. Ночной профиль (22:00-08:00)

```python
def chart_night(cgm):
    night = [r for r in cgm if r[0].hour < 8 or r[0].hour >= 22]
    if len(night) < 10:
        return None

    fig, ax = plt.subplots(figsize=(7.5, 2.2), dpi=170)
    ts = [r[0] for r in night]
    vs = [r[1] for r in night]

    # Зона гипогликемии
    ax.axhspan(0, 3.9, alpha=0.08, color='#E74C3C')
    ax.axhline(3.9, color='#E74C3C', lw=0.7, ls='--', alpha=0.5)

    # Кривая (фиолетовая для ночи)
    ax.plot(ts, vs, color='#8E44AD', lw=1.8, zorder=3)
    ax.fill_between(ts, vs, min(vs) - 0.3, alpha=0.06, color='#8E44AD')

    # Красные точки гипогликемии
    hypo = [(r[0], r[1]) for r in night if r[1] < 3.9]
    if hypo:
        ax.scatter([h[0] for h in hypo], [h[1] for h in hypo],
                  color='#E74C3C', s=20, zorder=5,
                  edgecolors='white', lw=0.7)

    # Маркер минимума (nadir)
    nadir = min(night, key=lambda r: r[1])
    ax.annotate(f'Минимум: {nadir[1]:.1f}', xy=(nadir[0], nadir[1]),
               xytext=(0, -14), textcoords='offset points',
               fontsize=6.5, fontweight='bold', color='#E74C3C', ha='center',
               bbox=dict(boxstyle='round,pad=0.2', fc='white',
                        ec='#E74C3C', alpha=0.9))

    # Dawn phenomenon: подъём 04:00-07:00
    dawn = [r for r in night if 4 <= r[0].hour < 7]
    if len(dawn) > 5:
        dmin = min(r[1] for r in dawn[:10])
        dend = dawn[-1][1]
        if dend - dmin > 0.8:
            ax.annotate(f'Dawn +{dend - dmin:.1f}', xy=(dawn[-1][0], dend),
                       xytext=(0, 10), textcoords='offset points',
                       fontsize=6, color='#F39C12', fontweight='bold', ha='center',
                       bbox=dict(boxstyle='round,pad=0.2', fc='white',
                                ec='#F39C12', alpha=0.85))

    ax.set_title('Ночной профиль глюкозы (22:00 — 08:00)',
                fontsize=8, color='#2C3E50', fontweight='bold', pad=6)
    # ... (оформление аналогично timeline)

    buf = BytesIO()
    fig.savefig(buf, format='png', dpi=170, bbox_inches='tight', facecolor='white')
    plt.close()
    buf.seek(0)
    return buf
```

### 5.3. Реакция на приём пищи (per-meal)

```python
def chart_meal(cgm, meal_time, response):
    """
    График реакции на один приём пищи.
    Окно: 30 мин до → 2.5 часа после.
    Цвет определяется величиной подъёма (rise).
    """
    window = [(t, g) for t, g in cgm
              if -1800 <= (t - meal_time).total_seconds() <= 9000]
    if len(window) < 8:
        return None

    rise = response['rise']
    # Цвет: зелёный (<1.5), жёлтый (<2.2), красный (>2.2 — Kraft criterion)
    color = ('#27AE60' if rise < 1.5 else
             '#F39C12' if rise < 2.2 else '#E74C3C')

    fig, ax = plt.subplots(figsize=(7.5, 2.0), dpi=170)
    ts = [w[0] for w in window]
    vs = [w[1] for w in window]

    ax.plot(ts, vs, color=color, lw=2, alpha=0.85)
    ax.fill_between(ts, vs, min(vs) - 0.2, alpha=0.06, color=color)

    # Горизонтальная линия baseline
    ax.axhline(response['base'], color='#95A5A6', lw=0.5, ls=':', alpha=0.4)
    ax.text(ts[0], response['base'] + 0.1,
           f'До еды: {response["base"]:.1f}', fontsize=5.5, color='#95A5A6')

    # Вертикальная линия момента еды
    ax.axvline(meal_time, color='#2C3E50', lw=0.8, ls='--', alpha=0.4)
    ax.text(meal_time, max(vs) + 0.15, 'Еда',
           fontsize=6, color='#2C3E50', ha='center', fontweight='bold')

    # Точка пика с подписью
    ax.plot(response['peak_t'], response['peak'], 'o',
           color=color, ms=6, zorder=5,
           markeredgecolor='white', markeredgewidth=0.8)
    ax.annotate(f'Пик: {response["peak"]:.1f}  (+{rise:.1f})',
               xy=(response['peak_t'], response['peak']),
               xytext=(5, 8), textcoords='offset points',
               fontsize=6.5, fontweight='bold', color=color,
               bbox=dict(boxstyle='round,pad=0.2', fc='white',
                        ec=color, alpha=0.9, lw=0.6))

    # Маркер восстановления (если произошло)
    if response['rec'] and response['rec'] < 300:
        rec_time = meal_time + timedelta(minutes=response['rec'])
        if ts[0] <= rec_time <= ts[-1]:
            ax.axvline(rec_time, color='#27AE60', lw=0.6, ls=':', alpha=0.3)
            ax.text(rec_time, min(vs) + 0.1,
                   f'Восстановление\n{response["rec"]:.0f} мин',
                   fontsize=5, color='#27AE60', ha='center')

    # ... (оформление аналогично timeline)
    buf = BytesIO()
    fig.savefig(buf, format='png', dpi=170, bbox_inches='tight', facecolor='white')
    plt.close()
    buf.seek(0)
    return buf
```

---

## Слой 6: Генерация PDF-отчёта (reportlab)

### Зачем reportlab, а не HTML → PDF

| Подход | Проблемы | Почему не подошёл |
|--------|----------|-------------------|
| wkhtmltopdf | Нужен headless browser, CSS @page ненадёжен | Непредсказуемая вёрстка, тяжёлая зависимость |
| Puppeteer/Playwright | Тоже browser-based, ресурсоёмко | Overkill для A4 с графиками |
| **reportlab** | Программная генерация, полный контроль | ✅ Детерминированный результат, лёгкая зависимость |

### Структура PDF (4 страницы)

```
Страница 1: ОБЗОР
├── Заголовок "Метаболический отчёт" + дата
├── Мета: кол-во замеров, период, приёмы пищи
├── Горизонтальная линия
├── 6 метрик в ряд (TIR, TBR, Mean, CV, GMI, Шаги) — цветовая кодировка
├── 24-часовой таймлайн глюкозы (chart_timeline)
└── Текстовое резюме дня (2-3 предложения)

Страница 2: НОЧЬ + ЕДА
├── "Ночной профиль" — заголовок
├── График ночного профиля (chart_night)
├── Текстовый анализ: гипо, алкоголь, dawn, fasting, ночная CV
├── "Реакция глюкозы на еду" — заголовок
├── Для КАЖДОГО приёма пищи:
│   ├── Заголовок: Тип — HH:MM  [Вердикт]
│   ├── КБЖУ строка (серым)
│   ├── График per-meal (chart_meal)
│   ├── Метрическая строка: baseline → пик (+дельта), время, скорость, восстановление
│   └── Глубокий анализ (0-3 блока из 6 эвристик)

Страница 3: ПЕРЕКРЁСТНЫЙ АНАЛИЗ
├── "Прогулка после еды"
│   ├── Завтрак + прогулка: подъём, восстановление
│   ├── Обед без прогулки: подъём, восстановление (или "не завершено")
│   └── Нормализованное сравнение на 100г углеводов + механизм (GLUT4)
├── "Стресс и вегетативная нервная система"
│   ├── HRV + интерпретация
│   ├── Resting HR + интерпретация
│   └── Каждое стресс-событие → глюкоза в этот момент + тренд
├── "Алкоголь: немедленный vs. отложенный эффект" (если был алкоголь + гипо)
│   ├── Немедленный: GI=100, но подъём ≈ 0
│   ├── Отложенный: nadir через N часов
│   └── Биохимия: этанол → NAD+/NADH → глюконеогенез заблокирован

Страница 4: РЕКОМЕНДАЦИИ
├── Карточки рекомендаций (цветная рамка + приоритет)
│   ├── [Высокий] Красная рамка — критичные (гипо + алкоголь)
│   ├── [Средний] Жёлтая/синяя — оптимизация (убрать сахар, добавить прогулки)
│   └── [Мониторинг] Серая — что добавить для 16-дневного анализа
└── Footer: версия, дата генерации, disclaimer
```

### Шрифты и кириллица

```python
from reportlab.pdfbase import pdfmetrics
from reportlab.pdfbase.ttfonts import TTFont

# macOS: Arial с кириллицей
FONTS = '/System/Library/Fonts/Supplemental/'
pdfmetrics.registerFont(TTFont('Arial', FONTS + 'Arial.ttf'))
pdfmetrics.registerFont(TTFont('ArialB', FONTS + 'Arial Bold.ttf'))

# Linux: нужно установить fonts-liberation или использовать DejaVu
# pdfmetrics.registerFont(TTFont('Arial', '/usr/share/fonts/truetype/liberation/LiberationSans-Regular.ttf'))
```

### Цветовая палитра

```python
GREEN  = '#27AE60'  # Хорошие метрики, мягкий подъём (<1.5)
YELLOW = '#F39C12'  # Предупреждение, умеренный подъём (1.5-2.2)
RED    = '#E74C3C'  # Проблема, сильный скачок (>2.2), гипогликемия
BLUE   = '#3498DB'  # Информация, активность, прогулки
PURPLE = '#8E44AD'  # Ночной профиль, ужин
DARK   = '#2C3E50'  # Основной текст
GREY   = '#95A5A6'  # Вторичный текст, мета-данные
LIGHT  = '#F4F6F7'  # Фон карточек
LINE   = '#D5D8DC'  # Рамки, разделители
```

### Запуск генерации

```bash
# Положить данные:
# data/cgm/*.xlsx     — экспорт из приложения CGM
# data/meals/*.csv    — экспорт из Airtable (Grid view → CSV)
# data/wearable/*.json — экспорт из Health Auto Export

python scripts/generate_pdf_v3.py
# Output: reports/v3-YYYY-MM-DD.pdf
```

---

## Слой 7: AI-промпт для глубокого анализа

Помимо автоматического PDF, система включает **7-слойный аналитический фреймворк** — промпт для LLM (~200 строк), который превращает сырые данные в клинически грамотный текстовый отчёт.

### Как использовать

1. Экспортировать CGM (копировать таблицу из Excel), Meals (CSV), Watch (JSON)
2. Загрузить в LLM (Claude, GPT-4) вместе с промптом `metabolic-analysis-v1.md`
3. Получить markdown-отчёт с глубоким анализом

### 7 слоёв анализа

#### Слой 1: Гликемическая кинетика (per-meal)

Для **каждого** приёма пищи — 8 метрик:

| Метрика | Как считать | Референс |
|---------|-------------|---------|
| Baseline | Среднее за 15 мин до еды (3 точки CGM) | Стартовая точка для дельты |
| Peak | Макс. значение 15-90 мин после еды | <7.8 ммоль/л — норма |
| Delta | Peak − Baseline | >2.2 = чрезмерный спайк (Kraft) |
| Time-to-Peak | Минут от еды до пика | <30 = быстрые углеводы |
| Recovery time | Возврат к Baseline ± 0.3 | >120 мин = нарушение |
| AUC incremental | Площадь под кривой выше Baseline (трапеция, 2ч) | Интегральная нагрузка |
| Скорость подъёма | Макс. Δ между соседними 5-мин точками | >0.5/5мин = резкий всплеск |
| Реактивная гипо | Падение >0.5 ниже Baseline через 2-4ч | Избыточный инсулиновый ответ |

**Обязательное сравнение:** фактический отклик vs. предсказанный по GL. Расхождение = персональная особенность.

**Формула AUC (трапецевидный метод):**
```
AUC = Σ [(G(t) + G(t+5)) / 2 − Baseline] × 5
для всех t где G(t) > Baseline, в окне 0-120 мин после еды
Единицы: ммоль/л × мин
```

#### Слой 2: Ночной и фастинговый профиль

| Метрика | Интерпретация |
|---------|---------------|
| Nadir (00:00-06:00) | <3.9 = ночная гипогликемия (опасно даже бессимптомная) |
| Dawn phenomenon (04:00-07:00) | >1.0 ммоль/л подъём без еды = выраженный кортизоловый выброс |
| Fasting glucose | >5.6 = преддиабетический маркер (с оговоркой на CGM лаг) |
| Ночная CV | >20% без еды = автономная дисрегуляция |
| Время последней еды → сон | <2ч = еда влияет на ночной профиль |

#### Слой 3: Общая вариабельность

TIR, TBR, TAR, Mean, SD, CV, MAGE, GMI (формулы см. выше).

#### Слой 4: Еда → Глюкоза (нетривиальные паттерны)

Промпт требует **не повторять GI/GL** из дневника, а искать:

1. **Комбинаторные эффекты:** жир + белок замедляют углеводный пик — на сколько минут?
2. **Fiber/Carbs ratio:** коррелирует ли >10% с меньшей дельтой?
3. **Персональный GI:** фактический отклик vs. табличный. Отклонение >20% = находка
4. **Кофе-эффект:** кофеин → кортизол → подъём без углеводов. Сравнить post-coffee vs. no-coffee meals
5. **Алкоголь:** этанол блокирует глюконеогенез → отложенная гипо через 6-12ч
6. **Время суток:** утренняя инсулинорезистентность (кортизол) vs. вечерняя (мелатонин ↓ инсулин)

#### Слой 5: Активность → Глюкоза

1. Пре/пост-прогулка → нормализация на грамм углеводов
2. EPOC-эффект: улучшенная инсулиновая чувствительность 2-4ч после нагрузки
3. Аэробная зона: Walking HR / (220 − возраст) → 60-70% = оптимально для утилизации глюкозы
4. Шаги как буфер: step_count коррелирует с TIR? (нужны ≥3 дней)

#### Слой 6: Стресс / HRV / Эмоции

1. HRV (SDNN) <30 мс = ↓парасимпатика → ↓инсулиновый ответ → ↑глюкоза
2. State of Mind (valence < 0) → кортизол → ↑глюкоза **без еды**
3. RHR >72 bpm = хронический стресс
4. SpO2 <95% = апноэ → фрагментация сна → ↑утренний кортизол

#### Слой 7: Интегральные выводы

**Metabolic Score (0-100):**
```
TIR:                       вес 30%  (85%+ = 30 баллов)
CV:                        вес 20%  (<24% = 20 баллов)
Средняя постпрандиальная
  дельта:                  вес 20%  (<1.5 = 20 баллов)
Ночная стабильность (CV):  вес 15%  (<15% = 15 баллов)
Среднее восстановление:    вес 15%  (<90 мин = 15 баллов)
```

Плюс: Топ-3 неочевидных инсайта, персональные триггеры, actionable рекомендации.

### Мета-правила промпта

1. **Никогда не пересказывай данные** — анализируй. "Глюкоза 8.0" бесполезно. "Дельта 3.1 за 20 мин — характерно для рафинированных углеводов без клетчатки" — полезно
2. **Привязка к таймлайну** — каждый инсайт с конкретным временем
3. **Сравнение приёмов между собой** — "обед дал дельту в 2.3× больше завтрака при близком GL"
4. **Учёт CGM-лага** — интерстиций отстаёт на 5-15 мин
5. **При ≥3 днях** — тренды: TIR по дням, weekend effect, адаптация
6. **При ≥7 днях** — корреляция Пирсона (GL vs. реальная дельта), рейтинг worst/best meals
7. **При 14-16 днях** — полный персональный профиль: продукты-друзья, продукты-враги, оптимальное время для углеводов
8. **Калибровка** — CGM в интерстиции ≠ венозная кровь. Разница ±0.5-1.0. Паттерны, не диагнозы

---

## Примеры реальных инсайтов

Всё нижеперечисленное обнаружено в **первый же тестовый день**:

### 1. Кофе без сахара поднимает глюкозу

Чёрный кофе: 0г углеводов, 2 ккал. Казалось бы, эффекта быть не может. Но кривая CGM показала подъём +0.6 ммоль/л через 25 минут.

**Механизм:** Кофеин стимулирует надпочечники → кортизол → печень расщепляет гликоген (запас углеводов в печени ~100г) → свободная глюкоза в кровь. По гликемическому эффекту эквивалентно ~6г чистой глюкозы.

**Практический вывод:** Пить кофе вместе с едой, а не натощак — тогда эффект кофеина "прячется" внутри пищевого пика.

### 2. Кола мягче ожиданий

Табличный GI колы = 63 (High). Ожидался резкий скачок. Реальный подъём — умеренный, потому что кола была выпита **вместе с донером** (20г жира + 30г белка).

**Механизм:** Жир и белок замедляют опорожнение желудка (gastric emptying). Кола не всасывается изолированно — она "ждёт" в желудке вместе с донером, и сахар поступает в кровь медленнее.

**Вывод:** Контекст еды важнее GI отдельного продукта. GI измеряется в лаборатории натощак для чистого продукта — в реальной жизни ты редко ешь что-то изолированно.

### 3. 20 минут ходьбы = ускоренное восстановление

Завтрак (47г углеводов) + прогулка 1.3 км за 20 мин → мягкий подъём, быстрое восстановление. Обед (90г углеводов) без прогулки → глюкоза не восстановилась до baseline.

При **нормализации на грамм углеводов** (обед имел 2x больше углеводов) — прогулка снижает гликемический отклик на десятки процентов.

**Механизм:** Мышечное сокращение активирует GLUT4-транспортёры — каналы, через которые глюкоза попадает в мышцы **без участия инсулина**. Не нужен спортзал, достаточно просто выйти пройтись.

### 4. Пиво: GI = 100, реальный подъём ≈ 0 (но...)

500мл крафтового пива (American Pale Ale) в 19:50. Табличный GI = 100 (максимальный). Немедленный подъём глюкозы — практически ноль.

Зато через **9 часов** — ночная гипогликемия: nadir 3.3 ммоль/л в 04:57 (клинически значимая). 3 замера ниже порога 3.9.

**Механизм:**
```
Этанол (~20г в 500мл крафта)
  → печень метаболизирует этанол → NAD+ конвертируется в NADH
    → без NAD+ невозможен глюконеогенез (синтез глюкозы из аминокислот/лактата)
      → во сне контр-регуляторные механизмы (адреналин, глюкагон) снижены
        → глюкоза падает без сопротивления
          → nadir 3.3 ммоль/л в 04:57

  → затем компенсаторный Dawn phenomenon:
    → кортизол + глюкагон → печень выбрасывает остатки гликогена
      → fasting glucose 6.4 (ложная тревога — это не инсулинорезистентность,
        а контр-регуляция после гипо)
```

**Вывод:** Для алкоголя GI бесполезен. Реальная опасность — отложенная гипогликемия через 6-12 часов. 500мл крафта = подавление глюконеогенеза на ~8-10 часов.

### 5. Стресс → глюкоза (без еды)

В 14:25 зафиксирован стресс в Apple Watch State of Mind (valence -0.52, label: "frustrated", association: "money"). В это же время глюкоза росла, хотя еды не было 1+ час.

**Механизм:** Тот же, что и с кофе: стресс → кортизол → печень выбрасывает запасённый сахар.

**Обратное тоже верно:** быстрое падение глюкозы (после пика) может **вызвать** раздражительность. Мозг потребляет 25% всей глюкозы и чувствителен к резким изменениям.

### 6. Два человека, одна еда — разные кривые

При параллельном мониторинге двух людей с одинаковыми CGM-сенсорами и ботами: одна и та же тарелка гречки дала разные гликемические профили. У одного — мягкий подъём +1.2, у второго — +0.6.

**Вывод:** Персональный GI существенно отличается от табличного. Единственный способ его узнать — измерить. Это и есть главная ценность CGM + аналитики.

---

## Структура проекта

```
health-analytics/
├── data/
│   ├── cgm/
│   │   └── [device_export].xlsx            # Excel из приложения CGM-сенсора
│   ├── meals/
│   │   └── Meal Log-Grid view.csv          # Экспорт из Airtable
│   └── wearable/
│       └── HealthAutoExport-YYYY-MM-DD.json # Из Health Auto Export app
│
├── prompts/
│   └── metabolic-analysis-v1.md            # 7-слойный AI-промпт (~200 строк)
│
├── scripts/
│   └── generate_pdf_v3.py                  # Полный генератор PDF (~760 строк)
│
└── reports/
    ├── YYYY-MM-DD.md                       # Markdown-отчёт (от LLM)
    └── v3-YYYY-MM-DD.pdf                   # PDF-отчёт (от скрипта)
```

---

## Как воспроизвести

### 1. Telegram-бот (30 мин)

```bash
# 1. Создать бота через @BotFather в Telegram → получить TOKEN
# 2. Получить API-ключи:
#    - OpenAI: https://platform.openai.com/api-keys (нужен GPT-4o access)
#    - Airtable: https://airtable.com/create/tokens (scopes: data.records:write, data.records:read)
# 3. Создать Airtable базу с 17 полями (см. раздел "Структура записи")
# 4. Развернуть n8n:

docker run -d --name n8n -p 5678:5678 -v ~/.n8n:/home/node/.n8n n8nio/n8n

# 5. В n8n UI: New Workflow → Webhook node (POST, path: food-tracker)
#    → Code node (JavaScript) → вставить код бота
#    → Activate workflow
# 6. Настроить Telegram webhook:

curl "https://api.telegram.org/bot<TOKEN>/setWebhook?url=https://<your-n8n>/webhook/food-tracker"
```

### 2. Apple Watch (5 мин)

1. Установить **Health Auto Export** из App Store
2. Настроить метрики: heart_rate, heart_rate_variability, resting_heart_rate, blood_oxygen_saturation, step_count, active_energy, walking_running_distance, walking_speed
3. Включить: Workouts, State of Mind
4. Экспорт: JSON, за нужный день

### 3. CGM-сенсор (2 мин на установку, 16 дней работы)

1. Купить CGM-сенсор (FreeStyle Libre, Hematonix GS1 или аналог)
2. Установить по инструкции (клеится на плечо)
3. В конце периода: экспорт данных через приложение → Excel/CSV
4. Убедиться в формате: `[Дата время | Глюкоза ммоль/л]`

### 4. Генерация отчёта

```bash
pip install openpyxl matplotlib reportlab

# Положить данные в папки:
# data/cgm/*.xlsx
# data/meals/*.csv (экспорт из Airtable: Grid view → Download CSV)
# data/wearable/*.json

python scripts/generate_pdf_v3.py
# → reports/v3-YYYY-MM-DD.pdf
```

### 5. AI-анализ (опционально)

Загрузить в LLM (Claude, GPT-4) одним промптом:
- Файл `prompts/metabolic-analysis-v1.md`
- Таблица CGM (можно копипастой из Excel)
- CSV из Airtable
- JSON из Health Auto Export

→ Markdown-отчёт с 7-слойным анализом, Metabolic Score, инсайтами и рекомендациями.

---

## Стоимость

| Компонент | Стоимость | Примечание |
|-----------|----------|-----------|
| CGM-сенсор | ~5000-8000 ₽ за 16 дней | Основная статья расходов |
| n8n | $0 (self-hosted) | Docker на любом сервере |
| Airtable | $0 | Free tier (до 1000 записей = ~160 дней) |
| GPT-4o Vision | ~$0.01-0.03 за фото | ~100 фото за 16 дней = $1-3 |
| Health Auto Export | $0 / ~$5 (pro) | Бесплатный tier достаточен |
| Python + библиотеки | $0 | pip install |
| LLM для анализа | $0-0.50 за отчёт | Зависит от модели |
| **Итого за 16 дней** | **~5000-8000 ₽** | API-затраты пренебрежимо малы |

---

## Ограничения и честный взгляд

1. **CGM — не медицинский диагноз.** Интерстициальная глюкоза ≠ венозная кровь. Паттерны видны отлично, абсолютные цифры — с погрешностью ±0.5-1.0 ммоль/л.

2. **GPT-4o Vision не идеален в оценке порций.** Визуальная оценка веса может отклоняться на 20-30%. Для трекинга — ок, для клинического исследования — нет. Можно повысить точность, если добавлять текстовое уточнение ("тут ~200г гречки").

3. **GI/GL — неточная метрика.** Персональная реакция отличается от табличной на 30-50%+. Главная ценность системы — в замене табличного GI на персональный.

4. **Нужна дисциплина фотографирования.** Забыл сфоткать = пробел в данных. Частично решается текстовым вводом в бот.

5. **Экспорт данных пока ручной.** CGM → Excel и Health → JSON делаются вручную раз в день. Автоматизация возможна (API некоторых CGM, Shortcuts + Health Auto Export → REST endpoint → n8n), но пока не реализована.

6. **16 дней — мало для статистики.** Для корреляций Пирсона и надёжных рейтингов "worst/best meals" нужно ≥7 дней. Для полного персонального профиля — все 14-16. Первые 2-3 дня — скорее калибровка.

7. **Одна точка данных — не паттерн.** "Кофе поднял глюкозу" на основе одного замера — это гипотеза. Чтобы подтвердить — нужно повторить 3-5 раз в разных условиях.

---

*Система создана для персонального использования и экспериментов. Не является медицинским инструментом. Любые решения о здоровье — после консультации с врачом.*
