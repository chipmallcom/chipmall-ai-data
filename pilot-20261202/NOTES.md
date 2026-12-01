# 试点状态（仅本地，未上线）

**试点 / 仅本地 / 未上线。** 不是当前可对外查询的库存服务，也不是实时接口。公开副本的主机仍未确定。本次没有部署、没有推送、没有改 catalog 或 www。

时间窗（Asia/Shanghai）：**2026-12-02 01:32:39 – 01:40:58**

依据：老板 2026-12-01 23:23（Asia/Shanghai）在问卷上选择「夜间继续，间隔至少 1 分钟」。既有红线仍生效。开始前已确认盒上没有正在跑的 www.chipmall.com 抓取进程。当时为凌晨 01:32，在 00:00–07:00 夜间窗口内；每次发请求前都看了时钟，全程未到 06:50。

---

## 做了什么

只请求官网产品详情页 HTML（未加载 CSS/JS/图片/PDF，未抓分类/品牌/列表/sitemap）。URL 全部来自已保存的本地文件 `pilot-20261201/html/` 中 HDC2010YPAR 那一页里的 `/products/detail/` 相关链接，没有上网发现新页。同目录另 3 页里没有额外的新详情链接。

HDC 页上原先有 11 条相关详情链接，其中 3 条已在 2026-12-01 试点取过，加上该页自身共 4 条已请求；剩余正好 8 条，全部作为本次上限取完后主动停止，不开始下一批。

实际 UA（8 行日志均为此完整字符串）：

`Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.6778.69 Safari/537.36`

共 **8** 次 GET，全部 HTTP **200**，无跳转，无 429 / 403 / 503，无 Just a moment / cf-mitigated 质询。串行，不并行。两次开始时间的间隔分别为：本批第一条无间隔，其后约 **70.9、71.0、71.0、71.0、70.8、70.9、71.3** 秒（均不低于 70 秒，也满足「上次完成后至少再隔 60 秒」）。

记录字段按 `../SPEC.md`。库存和价格只来自当次打开的页面，没有从旧的 24,367 条抄。每条都有 `data_as_of`（本次请求时间，Asia/Shanghai，带偏移）和 `data_as_of_label`。`is_historical` 均为 **true**（页面慢同步，不是已核实的当前接口）；另有 `source_type`: `www_page_snapshot`。`source` 为：`www.chipmall.com 详情页慢速本地同步（非接口）`。未把页内 `price_valid_until` 当作 `data_as_of`。`mpn` 用厂家料号。图片和 PDF 只保留官网原链接，未下载。

---

## 对上一轮 4 条的纠正

原 `pilot-20261201/records.jsonl` **未覆盖**，其中 `is_historical` 仍为 false（那是当时的原文）。按 SPEC，页面慢同步不应标 false。已另存纠正稿：

- `pilot-20261201/records.corrected.jsonl`（仅纠正后的 4 条）
- `pilot-20261202/records.including-pilot1-corrected.jsonl`（纠正后的 4 条 + 本次 8 条，共 12 条）

纠正内容：`is_historical=true`，增加 `source_type=www_page_snapshot`，并改写 `data_as_of_label`。`data_as_of` 时间与库存数字仍是当时抓取的值，没有改。

---

## 已跳过的 URL 及原因

从 HDC 本地 HTML 中跳过（已在 2026-12-01 请求过）：

- https://www.chipmall.com/products/detail/temperature-and-humidity-sensor_ti-hdc2010ypar_c78968683
- https://www.chipmall.com/products/detail/temperature-and-humidity-sensor_aosong-guangzhou-elec-hr202l_c79969826
- https://www.chipmall.com/products/detail/temperature-and-humidity-sensor_aosong-guangzhou-elec-dht11_c46371960
- https://www.chipmall.com/products/detail/temperature-and-humidity-sensor_bosch-sensortec-bme280_c63173215

没有因 `_0` 或 usd/usb 而跳过的详情路径。未从分类、品牌、列表或 sitemap 寻找更多地址。

---

## 解析缺口

8 条都能解析到料号、厂家、库存、阶梯价等。共同现象：页面内嵌数据里另有 `price_valid_until=2024-11-13`，未用作 `data_as_of`。本次有两页主库存为 0（GXHT3WC、HIH5030-001），这是当时页面上的数字，不是缺失后自行填写。另外：GXHT3WC、GXHTC3C 的页面主 `ladder_price` 为空，所以记录里的主 `price_breaks` 也是空的；价格只出现在其它供货行（`offers`）里。这是页面数据本身如此，没有用别的来源补写主阶梯价。


---

## 本目录文件

- `requests.log`（含完整 UA）
- `records.jsonl`（本次 8 条）
- `records.including-pilot1-corrected.jsonl`
- `html/`（详情页 HTML 及响应头）
- `NOTES.md`（本说明）

catalog.chipmall.com 现网与本地 `records.jsonl`（24367）、catalog-deploy HEAD `b467c6a016a8cf266069f88fa1e05d8a3d78c518` 本次均未改动。
