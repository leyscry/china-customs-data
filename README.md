# 中国海关统计月报（结构化 CSV）

抓自海关总署公开统计平台 `stats.customs.gov.cn` 的英文站（`/queryDataForEN/queryDataListEn`），
按“数据集 × 月份”落成 CSV，一个月一个文件，UTF-8，可直接用 pandas / DuckDB 读。

只放数据，抓取代码在私有仓里。

## 目录结构

```
<dataset>/<dataset>_<YYYYMM>.csv
```

例：`hs8-imp-rmb/hs8-imp-rmb_201501.csv`

## 数据集

| dataset | HS 位 | 进出口 | 计价 | 覆盖 |
|---|---|---|---|---|
| `hs8-imp-rmb` / `hs8-exp-rmb` | 8 | 进口 / 出口 | 人民币 | 2015-01 → 最新 |
| `hs6-imp-rmb` / `hs6-exp-rmb` | 6 | 进口 / 出口 | 人民币 | 2015-01 → 最新 |
| `hs6-imp-usd` / `hs6-exp-usd` | 6 | 进口 / 出口 | 美元 | 2015-01 → 最新 |
| `hs8-imp-usd` / `hs8-exp-usd` | 8 | 进口 / 出口 | 美元 | 2015-01 → 最新 |
| `hs4-imp-rmb` / `hs4-exp-rmb` | 4 | 进口 / 出口 | 人民币 | 近 24 个月 |
| `hs4-imp-usd` / `hs4-exp-usd` | 4 | 进口 / 出口 | 美元 | 近 24 个月 |
| `hs2-imp-rmb` / `hs2-exp-rmb` | 2（章） | 进口 / 出口 | 人民币 | 近 24 个月 |
| `hs2-imp-usd` / `hs2-exp-usd` | 2（章） | 进口 / 出口 | 美元 | 近 24 个月 |
| `us-hs6-imp-rmb` / `us-hs6-exp-rmb` | 6 | 进口 / 出口 | 人民币 | 近 24 个月（对美口径） |
| `world-hs2-imp-rmb` / `world-hs2-exp-rmb` | 2（章） | 进口 / 出口 | 人民币 | 近 24 个月（贸易伙伴 × 章） |

目前共 20 个数据集、1424 个 CSV（8×142 + 12×24）。其中 HS6 / HS8 × 进/出 × 人民币/美元 这 8 个是深历史
（2015-01 起，各 142 个月），其余是近 24 个月滚动。

## 字段

HS2 / HS4 / HS6：

```
Date of data, Commodity code, Commodity, Renminbi Yuan | US dollar
```

HS8：

```
Date of data, Commodity code, Commodity, Quantity, Unit,
Supplementary Quantity, Supplementary Unit, Renminbi Yuan | US dollar
```

贸易伙伴维度（`world-hs2-*`）：

```
Date of data, Trading partner code, Trading partner, Commodity code, Commodity, Renminbi Yuan
```

- `Trading partner code`：海关自编的伙伴代码（如 502 美国、110 香港、116 日本）
- 一行 = 某伙伴 × 某章；伙伴总量对同一文件按月加总即可得到

- `Date of data`：统计月，`YYYYMM`
- `Commodity code`：HS 编码，按数据集补零到 2/4/6/8 位
- 金额单位为元 / 美元，已去掉千分位逗号（整数）
- `Quantity` / `Supplementary Quantity`：第一/第二计量单位下的数量

## 数据质量说明

2026-12-17 之前落盘的文件里，有一类**错列行**：原站导出的 CSV 中，商品名本身带逗号
（`Coffee, tea, maté and spices`）、导出时又没加引号，于是一行被拆成多列、金额右移。
按列名读（`pandas.read_csv`、`csv.DictReader`）会静默漏算——HS6 单月因此少 1.08%，
HS8 更严重。所有受影响文件已在 2026-12-17 统一修复，抓取链路也改为落盘前就修，新文件不会再出现。

排查方式（自己核对用）：

```python
import pandas as pd
df = pd.read_csv("hs6-imp-rmb/hs6-imp-rmb_202506.csv")
assert df.notna().all(axis=None)          # 有错列行时这里会挂
print(df["Renminbi Yuan"].sum() / 1e8)    # 与 hs2-imp-rmb 同月合计应完全相等
```

一致性：`world-hs2-*`（伙伴 × 章）按伙伴加总 = `hs2-*`（按章）同一月份合计，
142 个月（2015-01→2026-10）逐月核对，差 0.00%。

## 派生表（`_derived/`）

| 文件 | 内容 |
|---|---|
| `_derived/top40-partners.csv` | 按最近 12 个月进出口合计排出的前 40 个贸易伙伴：`rank, partner_code, partner, import_rmb, export_rmb, total_rmb, share` |

`share` 是占全部伙伴合计的比例（不含中国自身口径的行）。每放一次数自动重算，
所以"Top 40"是可复算的滚动结果，不是人工挑选。当前 Top 40 合计约占 87%。

## 放数记录（`_releases/`）

`_releases/<YYYYMM>.csv`，字段 `month, detected_at, run`：这个月的数是什么时候被探到已发布的。
攒几个月可以看出真实放数日期分布（海关并不固定在 20 号）。

## 更新节奏

海关每月 20–25 日发布上月数据。仓库由 GitHub Actions 定时抓取，新的月份出现后自动加进来，
已有文件内容不变时不重写。

## 说明

数据来源为海关总署公开发布的月度统计，仅供研究与分析使用，口径与官方发布一致；
如与官方口径有出入，以海关总署公布为准。
