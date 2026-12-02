# Chipmall AI 数据草稿（不是网站，不是当前库存）

**状态：草稿 / DRAFT / NOT A WEBSITE / NOT LIVE INVENTORY。**

官方产品网站是 [https://www.chipmall.com](https://www.chipmall.com)。本仓库只存放给 AI 使用的料号与库存数据草稿，以及字段说明。没有开启 GitHub Pages，不是另一个 Chipmall 网站，也不能代替官网查询当前库存。

- 本仓库与 [catalog.chipmall.com](https://catalog.chipmall.com) 使用的 `chipmall-catalog` 仓库无关，请不要把这里的文件发布到那个站点。
- 每条库存记录都必须有 `data_as_of`（数据截止时间，Asia/Shanghai）。
- 目前这些数字来自很慢地打开官网产品详情页时的页面快照，不是实时现货接口。`is_historical` 为 `true`。
- 请勿把本仓库里的库存当作下单依据。下单、账户和结账只在 www.chipmall.com。

## 文件

| 文件 | 说明 |
| --- | --- |
| `SPEC.md` | 一条公开记录应包含的字段 |
| `query.md` | 只读按料号查询的规格。主机未定，没有可调用的线上地址 |
| `llms.txt` | 给 AI 读的说明草稿。其中的网址是占位符，不是已上线地址 |
| `example-record.historical.json` | 一条更早的历史格式示例（2026-11-03），不是当前库存 |
| `pilot-20261201/` | 2026-12-01 夜间试点 4 条页面快照（records.jsonl 为纠正稿，is_historical 均为 true） |
| `pilot-20261202/` | 2026-12-02 凌晨续同步 8 条页面快照 |
| `popular-searches/2026-12-03/` | 2026-12-03 00:44:01（Asia/Shanghai）首页 Popular Searches 快照，70 条 SKU。不是库存，没有价格 |

没有上传官网页面的完整 HTML，以免在 GitHub 上再放一份网页拷贝。

## 目前有哪些快照

两夜累计 12 条页面快照。都写明了数据截止时间，`is_historical` 均为 true，都不是实时接口。其中 GXHT3WC 和 HIH5030-001 当时主库存是 0，不能当成有货。

2026-12-01 23:16–23:21（Asia/Shanghai）：HDC2010YPAR、HR202L、DHT11、BME280。

2026-12-02 01:32–01:41（Asia/Shanghai）：AHT20-F、GXHT3WC、GXHTC3C、CDP-07A、CHR03-3035-S、HIH5030-001、AHT21B、CHR01-2025-S。共 8 次请求，间隔约 71 秒，全部 HTTP 200。使用普通桌面 Chrome 标识，不是搜索引擎标识。

## Popular Searches（2026-12-03）

`popular-searches/2026-12-03/` 是官网首页 Popular Searches 区块在 **2026-12-03 00:44:01（Asia/Shanghai）** 的公开列表快照，共 **70** 条 SKU。`source_type` 为 `www_homepage_popular_searches`。这不是实时库存，也没有价格，不能当现货或下单依据。文件：`records.jsonl`（每行一条）、`records.json`、`NOTES.md`。本仓库仍然不是网站。

## 不要做的事

- 不要开启本仓库的 GitHub Pages。
- 不要把这些文件部署到 catalog.chipmall.com 或 www.chipmall.com。
- 不要把旧的 24,367 条 catalog 记录当成当前有货放进本仓库。
