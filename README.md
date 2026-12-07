# dsh-myStartPak — стартовый набор плагинов для DeepSeek Harness

Это «стартовый набор» плагинов, которые я ставлю на DeepSeek Harness при первом запуске.
Набор нужен, чтобы с самого начала повысить качество работы ДСХ: экономия контекста,
устойчивость к обрывам сессий, поиск вне платных инструментов, скиллы, схемы и память.

## Как это использовать

Сценарий: я прихожу к другу и помогаю ему настроить ДСХ.

1. Я даю агенту ссылку на этот репозиторий.
2. Агент читает [AGENTS.md](./AGENTS.md), формирует себе список задач (по одному шагу на плагин).
3. Агент проходится по списку и выполняет все установки + настройки.
4. По итогам агент отчитывается, что установил и настроил, и перезапускает ДСХ, если это требуется.

Фактически этот репозиторий — это список задач с инструкциями; устанавливает и настраивает всё агент по источникам.

## Состав набора

| # | Плагин | Что делает | Источник | Установка |
|---|--------|-----------|----------|-----------|
| 1 | **awesome-dsh-plugin** | Курируемый каталог (маркет) плагинов для ДСХ — как основной источник поиска других плагинов | [github.com/awesome-dsh-plugin/awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/tree/main) | Не устанавливается (справочник) |
| 2 | **billion-context** | Управление контекстом: сжатие истории сессии, ~5× меньше токенов, 96–99% попаданий в префикс-кэш | [github.com/ranxianglei/billion-context](https://github.com/ranxianglei/billion-context) | `dsh plugin --profile web add billion-context` |
| 3 | **dsh-auto-continue** (v0.4.7) | Автопродолжение сессии после обрывов: 429/rate-limit, исчерпанный квота/quota, пустой ответ, заданные коды ошибок | [github.com/spix18/dsh-auto-continue](https://github.com/spix18/dsh-auto-continue) | `dsh plugin --profile web add dsh-auto-continue@0.4.7` |
| 4 | **dsh-free-search** | Бесплатный веб-поиск для ДСХ: 40+ движков (Bing/DuckDuckGo/Exa/Tavily/Keenable/Firecrawl/Parallel/Brave/Zhipu/You.com и др. без ключа), плюс платные движки с ключами | [github.com/dddmuc/dsh-free-search](https://github.com/dddmuc/dsh-free-search) | `git clone` + `dsh plugin --profile web add /path/to/dsh-free-search` |
| 5 | **mattpocock/skills** | Набор скиллов «для настоящих инженеров» (27 скиллов); ставится через обёртку `dsh-mattpocock-skills-deck` | [github.com/mattpocock/skills](https://github.com/mattpocock/skills) | `dsh plugin --profile web add dsh-mattpocock-skills-deck` |
| 6 | **archify** | Навык рисования архитектурных схем (skill-only bundle, навык Archify) | [github.com/tt-a1i/archify](https://github.com/tt-a1i/archify) | `dsh plugin --profile web add @tt-a1i/archify-dsh@1.2.0` |
| 7 | **MemOS** (локальный плагин) | Память для агента: персистентная память, гибридный поиск (FTS5 + вектор), эволюция скиллов, Multi-agent, Viewer на 127.0.0.1:18801 | [github.com/MemTensor/MemOS](https://github.com/MemTensor/MemOS/tree/main) | Одна команда-установщик или `dsh plugin --profile web add @memtensor/memos-local-plugin@<version>` |
| 8 | **dsh-chat-import** | Импорт истории переписки из 25+ AI-агентов (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Cline, Zed, Hermes, DSH и др.) в ДСХ как продолживаемые сессии — вызовы инструментов, рассуждения и результаты сохраняются; есть обратный экспорт и синхронизация | [github.com/Nwflower/dsh-chat-import](https://github.com/Nwflower/dsh-chat-import) | `dsh plugin --profile web add dsh-chat-import` |

## Порядок установки

См. [AGENTS.md](./AGENTS.md) — там полный список задач и детальные инструкции по каждому плагину.

## Что намеренно не входит в набор

- Плагины-панели и локальные швы (restart-button, connectors-panel, hindsight-panel, supabase-panel, times-digest) — это локальные дополнения моей среды, не часть универсального стартового набора.
- `@openviking/dsh-memory-plugin` — альтернатива памяти; здесь намеренно используется MemOS.
- `dshmarket` — маркет-индекс; awesome-dsh-plugin взят как основной справочник.

## Лицензия

MIT — см. [LICENSE](./LICENSE).
