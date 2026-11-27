# Отчёт по лабораторной работе 3 (вариант 2)

**Предметная область (сквозной кейс ЛР № 1–2):** Кибербезопасность и защита информации
**Дата прогона:** 2026-11-27 07:27

## 1–3. Модель, версия, авторизация
- Провайдер: `ollama`, модель: `qwen3.5:9b`, версия/сборка: `56671c2ab938`
- Параметры: temperature=0.0, seed=42, max_tokens=800
- Параметры Ollama: think=False, num_ctx=8192, presence_penalty=0.0; версия: ollama version is 0.40.18; GPU: Tesla T4, 15360 MiB
- Авторизация: локальная модель, ключи не нужны


## 4–5. Системный промпт и JSON Schema
Версия промптов v1.1; тексты — `prompts/`, хэши — `prompt_versions.md`.
Схема: `prompts/translation_schema.json` (segment_id, translation, used_terms, warnings);
проверка: синтаксис JSON → Pydantic → segment_id, непустой перевод, доля кириллицы ≥ 50 %.

## 6. Режимы zero / controlled / few-shot (12 сегментов) и сравнение с NMT
Доля валидных JSON-ответов, %: {'controlled': 100.0, 'fewshot': 100.0, 'zero': 100.0}

Соблюдение глоссария (19 вхождений терминов; ручных решений 41 из 41):

| system | occurrences | violations_auto | compliance_auto_% | false_positives | undecided | violations_checked | compliance_checked_% |
|---|---|---|---|---|---|---|---|
| zero | 19 | 10 | 47.4 | 0 | 0 | 10 | 47.4 |
| controlled | 19 | 4 | 78.9 | 4 | 0 | 0 | 100.0 |
| fewshot | 19 | 3 | 84.2 | 3 | 0 | 0 | 100.0 |
| MarianMT | 19 | 14 | 26.3 | 2 | 0 | 12 | 36.8 |
| NLLB | 19 | 10 | 47.4 | 1 | 0 | 9 | 52.6 |

Сводная таблица систем (задание Г):

| system | type | json_valid_% | mean_latency_s | violations_checked | compliance_checked_% | mixed_words | latin_words | length_ratio | same_as_reference |
|---|---|---|---|---|---|---|---|---|---|
| zero | LLM | 100.0 | 4.34 | 10 | 47.4 | 0 | 0 | 1.0 | 1 |
| controlled | LLM | 100.0 | 3.38 | 0 | 100.0 | 0 | 0 | 1.02 | 1 |
| fewshot | LLM | 100.0 | 2.89 | 0 | 100.0 | 0 | 0 | 1.0 | 1 |
| MarianMT | NMT | — | — | 12 | 36.8 | 0 | 0 | 1.04 | 1 |
| NLLB | NMT | — | — | 9 | 52.6 | 0 | 0 | 0.99 | 1 |

Разметка (controlled): bold: сохранена, list: сохранена, code: сохранена.
Модальность: модальных сегментов нет.
Смешанный алфавит / латиница (смешанные/латинские слова): zero: 0/0, controlled: 0/0, fewshot: 0/0, MarianMT: 0/0, NLLB: 0/0.

Рисунки:
- `figures/repair_effect.png`
- `figures/style_markers.png`
- `figures/terminology_compliance.png`

## 7. Анализ ошибок
Экспертных решений: 6

- **s001** → fewshot: Терминология: few-shot точно передал 'планёр' и 'управление доступом'; zero и NMT использовали бытовой эквивалент 'кузов самолёта' и кальку 'контроль доступа'
- **s002** → controlled: Точность: controlled точно передал смысл 'уничтожить, разоблачить, изменить'; zero-shot и NMT использовали 'нападение' вместо 'атака'
- **s003** → controlled: Терминология и стиль: controlled сохранил 'аудит' и структуру; NMT использовал 'ревизию', а zero-shot звучит неестественно ('систематизированный')
- **s004** → fewshot: Терминология: few-shot точно передал 'область аудита'; zero и NMT использовали 'объем аудита', а MarianMT — кальку 'сфера охвата ревизии'
- **s005** → controlled: Точность: controlled передал 'обеспечивает уверенность' (assurance); zero-shot и few-shot написали 'сущность', NMT перевёл 'entity' как 'субъект', потеряв смысл
- **s006** → fewshot: Терминология: few-shot точно передал 'подлинность' и 'сущность'; zero-shot и NMT использовали 'аутентичность' или 'достоверность' вместо строгого термина глоссария

## 8. Terminology repair
Случаев: 5; нарушений до/после: 5 / 6; средний unchanged_ratio: 0.96. Подробно — `results/repair_cases.csv`.

## 9. Стиль A / B
Сегментов: 3; нарушений глоссария A/B: 1 / 1; см. `results/style_comparison.csv`.

## 10. Ограничения и вывод
Ограничения: 12 сегментов, одна модель, temperature=0.0; терминологическая QA — эвристика с ручным подтверждением.

Вывод: см. блок 14 ноутбука.
