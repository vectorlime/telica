---
paths:
  - "src-tauri/**"
---

# Ядро (`src-tauri/`)

| Файл | Что внутри |
|---|---|
| `src-tauri/src/lib.rs` | состояние (`AppState`), все Tauri-команды, автосохранение (15 с), загрузка/миграции |
| `src-tauri/src/model.rs` | модель и формат данных (`FORMAT_VERSION` = 8), `Universe::grow/connect/place/remove`, шансы (`weight`, `odds`, `reach`, круги причин — `cause_rings`), миграции `migrate_v1…v6`, пустой мир (`World::empty`), демо-мир (`World::demo`: тесты и `npm run demo` — `TELICA_DEMO=1`, база в памяти) |
| `src-tauri/src/sim.rs` | итоги (`refresh`), прогноз по цепочке ядер (`health`, `health_planned`), план действий, раскладка (минусы слева, плюсы справа, нейтроны — в боковой сфере справа), тесты |
| `src-tauri/src/store.rs` | SQLite `~/.telica/world.db`: таблицы + FTS5-индекс `search`; запись всего мира одной транзакцией |
| `src-tauri/src/search.rs` | нормализация текста для поиска по-русски (регистр, ё→е, Snowball, защита коротких слов) |
| `src-tauri/src/ai.rs` | Проводник: «Подсказать» (`expand`) и «Вывод» (`conclude`); три способа (`Via`): Claude API (`claude-opus-5-5`, raw HTTP, structured output, ключ `ANTHROPIC_API_KEY`), Claude Code (`claude -p`, подписка), Ollama (`localhost:11434`); выбор — `src/guide.ts` (localStorage), окно настроек — `src/guideDialog.ts` |
| `src-tauri/src/secret.rs` | ключ Claude API, зашифрованный паролем пользователя (Argon2id + ChaCha20-Poly1305); зашифрованный лежит в localStorage, открытый — только в памяти Rust (`ai.rs`) |
| `src-tauri/src/blob.rs` | файлы хранилищ типа «Байты»: папка `~/.telica/store/<карта>-<элемент>/`, чтение/запись, список |
| `src-tauri/src/pult.rs` | пульт: Lua 5.4 (`mlua`) в песочнице, функции программ (`install`), запуск процессов, терминал (`Term`), тесты |
| `src-tauri/src/pattern.rs` | шаблоны Lua (`string.find/match/gmatch/gsub`) для пульта — как в Lua 5.4, но останавливаются по ■; тест сверяет с настоящим Lua |
| `src-tauri/src/music.rs` | скачивание трекерных модулей с modarchive.org в `~/.telica/music` (модуль пользователя) |
| `src-tauri/src/attach.rs` | вложения элементов: копия файла в `~/.telica/files/`; удалённое пользователем уходит в `~/.telica/files/deleted/`, а не стирается |
| `src-tauri/src/i18n.rs`, `src-tauri/src/i18n/` | переводы текстов, рождающихся в Rust (`tr`, `trf`, `Msg::new`): русский → английский, казахский |

- Команда, меняющая карту, идёт через `with_universe` (`lib.rs`): он сам пересчитывает итоги и раскладку и помечает
  поисковый индекс устаревшим.
- `snapshot` получает `rev` прошлого ответа и возвращает `null`, если мир и сообщение не изменились. Данные, которых нет
  в `revision`, дойдут до интерфейса только с полным снимком — раз в 5 секунд.
- Тексты для пользователя — литералом в `tr` / `trf` / `Msg::new` и строкой в `src-tauri/src/i18n/<область>.rs` с английским и
  казахским переводом. Тест в `i18n.rs` падает, если перевода нет, он не используется или не совпали `{подстановки}`.

## Где что менять

| Задача | Файлы |
|---|---|
| Новая команда интерфейс → ядро | `lib.rs` (команда + `generate_handler!`), `api.ts`, вызов в `main.ts`/`panel.ts` |
| Поведение зарядов, шансы, план | `sim.rs` (+ тест там же) |
| Раскладка этапов | `sim.rs` → `arrange`, `Layout` |
| Новый тип частицы/связи | `model.rs` (`Particle`/`LinkType`, `child_link`, `infer_link`), `theme.ts` (`growOptions`, `canLink`), `scene.ts` |
| Подсказки ИИ | `ai.rs` (`SYSTEM`), контекст — `Universe::describe` в `model.rs` |
| Поиск | `search.rs` (нормализация), `store.rs` (`reindex`, `find`), UI — конец `main.ts` |
