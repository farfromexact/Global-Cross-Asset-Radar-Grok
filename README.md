# Grok 按需四报告归档

Grok 的完整研究包括全球、商品、Free Report 和 A 股收盘 Radar。每次运行独立研究四篇，使用一个北京时间信息截点。A 股从 `farfromexact/China-Equity-Engine` 读取股票摘要，并只回查 Grok 自己的历史报告。[Grok 启动语](https://github.com/farfromexact/AI-prompt-repository/blob/main/START_HERE.md#grok) · [最新报告目录](latest/) · [历史索引](manifests/runs.json)

四篇共用一份 `inbox/grok/radar-full-<标识>.md` 收件。后台依次读取 `global`、`commodities`、`free`、`china_equity` 标记，在同一个 `reports/YYYY/MM/DD/<run_id>/` 目录归档四篇 Markdown 和四份 JSON，回读原件后更新 `latest/`。历史目录和最新目录中，A 股的文件名为 `china_equity.md` 和 `china_equity.json`。

完整四篇的归档格式为 `grok_text_archive_v3`。指定原三篇时用 `radar-<标识>.md`，只做 A 股用 `china-equity-<标识>.md`。在 `latest/run.json` 的 `report_runs` 查各篇对应的 run_id，经 `manifests/runs.json` 定位历史原件。旧指针各篇共用顶层 run_id。回执位于 `receipts/grok/`，状态为 `archived` 时可从回执获取该次报告的链接。

各篇从本仓北京时间 2026 年 11 月 15 日起的有效历史选择前序，首期依据当时可核的资料独立成稿。Free Report 自主选题。股市判断在 A 股报告中保留原始数据链接、市场日期和证据局限。

`Archive Grok Inbox` 响应人工提交。维护者可手动运行 `check` 模式，在临时 Git 仓测试四篇归档并只读复核已有档案。旧结构化报告、双篇和三篇历史继续按各自当期合同校验。校验包的源提交及文件哈希见 `config/grok-publication.json`。

下方为历史晨晚流程说明，保留原自动化及报告入口；它不是当前按需启动步骤。

---


# Global-Cross-Asset-Radar-Grok

Grok Bot archive for the weekday morning and evening **全球跨资产机会雷达** (Global Cross-Asset Opportunity Radar).

这是 Grok Bot 的晨间 / 晚间「全球跨资产机会雷达」归档仓库。本仓库只保存研究归档，不执行下单，也不在脚手架里预写任何行情、价格或交易结论。

## Schedule / 时刻

| Edition | Clock | Timezone | Days |
|---|---|---|---|
| morning 晨间 | 07:50 | Asia/Shanghai | weekdays |
| evening 晚间 | 19:50 | Asia/Shanghai | weekdays |

## Six-file archive protocol / 六文件归档

Each run writes these six paths on `main`, then re-reads them before claiming success:

1. `reports/YYYY/MM/YYYY-MM-DD_{edition}.md`
2. `reports/YYYY/MM/YYYY-MM-DD_{edition}.json`
3. `latest/{edition}.md`
4. `latest/{edition}.json`
5. `status/{edition}_latest.json`
6. `manifests/reports.json`

`{edition}` is `morning` or `evening`. `latest/` currently holds only a placeholder. `manifests/reports.json` is an empty index. Status files are stubs with `archive_status` set to `empty`.

## Layout / 目录

- `prompts/` — morning and evening are Cong's `radar_2026-10-12_stock_v1`, split from one upload. See `prompts/PROMPT_SOURCE.md`.
- `reports/YYYY/MM/` — historical reports. Placeholder for `2026/10` only. No market reports are included.
- `latest/` — latest successful morning/evening pair, once a real run exists.
- `status/` — per-edition archive status.
- `manifests/` — report index.
- `config/` — archive policy (repo name retargeted to this repository).
- `docs/` — schedule/archive instructions and `docs/GROK_BOT_RUNBOOK.md`.
- `schemas/` — report and manifest JSON Schema.
- `templates/` — empty report templates, not published reports.

## Weekly reviews (Mission Control)

`reports/2026/11/` — Mission Control 周复盘 markdown (week 6, 2026-11-01). Outside the morning/evening six-file protocol; not indexed in `manifests/reports.json`.

## Privacy / 可见性

This repository was intended to be **private**. It is currently **public** on GitHub. Do not put secrets, account data, or credentials here.

## Source / 来源

Schemas, templates, and archive instructions were copied from the public sibling `farfromexact/Global-Cross-Asset-Radar` and retargeted to `farfromexact/Global-Cross-Asset-Radar-Grok`. Both prompts are Cong's 2026-10-29 upload of `radar_2026-10-12_stock_v1`. Historical `reports/` from the sibling were not copied. Market content belongs only in files a real run writes later.

