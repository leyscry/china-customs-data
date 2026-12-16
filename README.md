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
| `hs6-imp-usd` / `hs6-exp-usd` | 6 | 进口 / 出口 | 美元 | 近 24 个月 |
| `hs8-imp-usd` / `hs8-exp-usd` | 8 | 进口 / 出口 | 美元 | 近 24 个月 |
| `hs4-imp-rmb` / `hs4-exp-rmb` | 4 | 进口 / 出口 | 人民币 | 近 24 个月 |
| `hs4-imp-usd` / `hs4-exp-usd` | 4 | 进口 / 出口 | 美元 | 近 24 个月 |
| `hs2-imp-rmb` / `hs2-exp-rmb` | 2（章） | 进口 / 出口 | 人民币 | 近 24 个月 |
| `hs2-imp-usd` / `hs2-exp-usd` | 2（章） | 进口 / 出口 | 美元 | 近 24 个月 |
| `us-hs6-imp-rmb` / `us-hs6-exp-rmb` | 6 | 进口 / 出口 | 人民币 | 近 24 个月（对美口径） |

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

- `Date of data`：统计月，`YYYYMM`
- `Commodity code`：HS 编码，按数据集补零到 2/4/6/8 位
- 金额单位为元 / 美元，已去掉千分位逗号（整数）
- `Quantity` / `Supplementary Quantity`：第一/第二计量单位下的数量

## 更新节奏

海关每月 20–25 日发布上月数据。仓库由 GitHub Actions 定时抓取，新的月份出现后自动加进来，
已有文件内容不变时不重写。

## 说明

数据来源为海关总署公开发布的月度统计，仅供研究与分析使用，口径与官方发布一致；
如与官方口径有出入，以海关总署公布为准。
