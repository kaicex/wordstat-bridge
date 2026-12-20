<p align="center">
  <img src="assets/marquee-1400x560.jpg" alt="Wordstat Bridge — MCP Яндекс Вордстата для Claude" width="100%">
</p>

<h1 align="center">Wordstat Bridge · Yandex Wordstat MCP</h1>

<p align="center">
  <b>Проверяйте частотность запросов, сравнивайте регионы и собирайте семантическое ядро в Claude или Codex.</b><br>
  Как Wordstat API, только без ключей и Yandex Cloud: данные берутся с wordstat.yandex.ru под вашим входом в Яндекс.
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/deohadmdopjheebclbepkpiboiafjieo?utm_source=github&utm_medium=referral&utm_campaign=wordstat-bridge"><b>Установить из Chrome Web Store</b></a> ·
  <a href="https://github.com/kaicex/wordstat-bridge/releases/latest/download/wordstat-bridge.mcpb"><b>Скачать для Claude Desktop</b></a> ·
  <a href="https://www.npmjs.com/package/wordstat-bridge-mcp">npm</a> ·
  <a href="https://tentek.pro/wordstat?utm_source=github&utm_medium=referral&utm_campaign=wordstat-bridge">Сайт</a> ·
  <a href="mailto:kayratdesign@gmail.com">Поддержка</a>
</p>

<p align="center">
  <a href="https://github.com/kaicex/wordstat-bridge/releases/latest"><img src="https://img.shields.io/github/v/release/kaicex/wordstat-bridge?label=%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F&color=f4432f" alt="Последняя версия"></a>
  <a href="https://www.npmjs.com/package/wordstat-bridge-mcp"><img src="https://img.shields.io/npm/v/wordstat-bridge-mcp?label=npm&color=e0391f" alt="npm"></a>
  <img src="https://img.shields.io/badge/MCP-Claude%20Desktop%20%C2%B7%20Claude%20Code-7a1d12" alt="Claude Desktop и Claude Code">
</p>

---

## Skills for Claude Code & Codex

[Install skills and MCP together / Установить навыки вместе с MCP](https://github.com/kaicex/tentek-plugins/tree/main/plugins/tentek-seo) · Claude Code & Codex. Choose this plugin or the standalone skills below to avoid duplicate setup.

[Подключите расширение и MCP / Set up the extension and MCP](https://tentek.pro/wordstat?utm_source=github&utm_medium=skills&utm_campaign=wordstat-bridge).
Скопируйте папку выбранного навыка целиком в `.claude/skills/` (Claude Code) или `.agents/skills/` (Codex) в корне проекта. Откройте новую сессию в проекте. Навык задаёт порядок действий, данные и инструменты предоставляет MCP.

Copy the selected folder into [Claude Code](https://code.claude.com/docs/en/skills) (`.claude/skills/`) or [Codex](https://developers.openai.com/codex/skills/) (`.agents/skills/`) in your project. Start a new session with the MCP connected.

- [Оценка спроса в Яндексе](skills/wordstat-demand/SKILL.md) · `/wordstat-demand` / `$wordstat-demand` — Проверь спрос на доставку цветов в Казани и отдели сезонные пики от обычных месяцев.
- [Семантическое ядро](skills/wordstat-keywords/SKILL.md) · `/wordstat-keywords` / `$wordstat-keywords` — Собери ядро для доставки цветов в Казани. Магазин работает до 20 часов.
- [Сравнение ниш](skills/wordstat-niches/SKILL.md) · `/wordstat-niches` / `$wordstat-niches` — Сравни в Казани букеты невесты и цветы в коробке. Какую категорию проверить первой?
<!-- skills-end -->

## С чего начать

> Сравни «ремонт телефонов» и «ремонт смартфонов» в Москве по месяцам за последний год. Покажи данные в таблице и отметь месяцы пикового спроса.

Уточните регион и период в запросе. Так легче отличить сезонный всплеск от устойчивого роста.

<p align="center">
  <img src="assets/screenshot-1.jpg" alt="MCP Яндекс Вордстата для Claude" width="49%">
  <img src="assets/screenshot-2.jpg" alt="Без ключей и Yandex Cloud" width="49%">
</p>

## Что можно спросить

- Сколько раз в месяц ищут фразу и что ищут вместе с ней
- Сколько ищут ровно эту формулировку — для списка до 50 фраз сразу
- Как менялся спрос по месяцам, неделям и дням: когда сезон
- В каких городах и регионах ищут чаще всего
- Собрать семантическое ядро: группы по смыслу, без дублей, с отсевом накрученных фраз и минус-словами

<p align="center">
  <img src="assets/screenshot-3.jpg" alt="Семантическое ядро" width="49%">
  <img src="assets/screenshot-4.jpg" alt="Сезонность и города" width="49%">
</p>

## Установка

1. **Расширение в браузер** — [Wordstat Bridge в Chrome Web Store](https://chromewebstore.google.com/detail/deohadmdopjheebclbepkpiboiafjieo?utm_source=github&utm_medium=referral&utm_campaign=wordstat-bridge) (Chrome, Яндекс Браузер и другие на Chromium).
   После установки откроется гид по остальным шагам.
2. **Выберите один способ подключения MCP-сервера.**
   - **Claude Desktop** — скачайте [`wordstat-bridge.mcpb`](https://github.com/kaicex/wordstat-bridge/releases/latest/download/wordstat-bridge.mcpb)
     и откройте двойным кликом.
   - **Claude Code** — одна команда:
     ```
     claude mcp add --scope user wordstat -- npx -y wordstat-bridge-mcp
     ```
   - **Codex CLI** — выполните `codex mcp add wordstat -- npx -y wordstat-bridge-mcp` и откройте новую сессию.
3. **Войдите в Яндекс** на wordstat.yandex.ru в том же браузере и повторите пример выше.

Бесплатно доступны 30 запросов и одно семантическое ядро в день. PRO снимает эти ограничения.

## English

**Yandex Wordstat MCP server for Claude and Codex.** Compare search volumes by city, check seasonality and group related keywords. Install the [Chrome extension](https://chromewebstore.google.com/detail/deohadmdopjheebclbepkpiboiafjieo?utm_source=github&utm_medium=referral&utm_campaign=wordstat-bridge), sign in to Yandex Wordstat and connect one MCP client using the commands above.

> Compare monthly demand for “ремонт телефонов” and “ремонт смартфонов” in Moscow over the last year. Show the data as a table.

## Как это работает

```
Claude / Codex
  │  MCP
  ▼
сервер Wordstat Bridge — на вашем компьютере
  │
  ▼
расширение в вашем браузере
  │
  ▼
wordstat.yandex.ru — под вашим входом в Яндекс
```

Фразы и ответы Вордстата не уходят на чужие серверы: только между сайтом Вордстата, расширением и
сервером на вашем компьютере.

---

Это репозиторий выпусков: здесь файл для Claude Desktop и история версий. Исходный код закрыт.

Не связан с ООО «Яндекс» и Anthropic, не официальный продукт. Вордстат и Яндекс — товарные знаки
ООО «Яндекс», Claude — товарный знак Anthropic.

© Tentek. Все права защищены.

---

[**Tentek**](https://github.com/kaicex/tentek-tools)  ·  [Tentek Poster](https://github.com/kaicex/tentek-poster-releases)  ·  [Парсер 2ГИС](https://github.com/kaicex/2gis-parser)
