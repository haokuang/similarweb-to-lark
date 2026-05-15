---
name: similarweb-to-lark
version: 1.0.0
description: "SimilarWeb PDF 报告 → 飞书表格：从本地 PDF 提取流量数据，写入飞书汇总表格指定行。"
metadata:
  requires:
    bins: ["lark-cli"]
---

# SimilarWeb PDF → 飞书表格

将本地 SimilarWeb PDF 报告中的流量数据提取并写入飞书汇总表格。

## 输入

- **PDF 路径**：`/Users/bytedance/scripts/top50_womenswear_dtc/similarweb_reports/<brand>.pdf`
- **飞书表格**：`https://bytedance.sg.larkoffice.com/sheets/IeiJsrXYQh3ZjCt2uTylT04bgxh?sheet=6jjD9m`

## 步骤 1：PDF 重命名（如未命名）

读取 PDF 第 1 页封面，找到品牌域名，按域名前缀重命名：

```bash
# 读取封面后手动 mv
mv "Website_Analysis_&_Insights.Jan_2026_-_Mar_2026.pdf" "<brand>.pdf"
```

## 步骤 2：读取表头，确认列位置

**每次写入前必须先读表头，不可依赖文档记忆。**

```bash
lark-cli sheets +read \
  --url "https://bytedance.sg.larkoffice.com/sheets/IeiJsrXYQh3ZjCt2uTylT04bgxh?sheet=6jjD9m" \
  --range "6jjD9m!A1:Z2"
```

**⚠️ 列位以实际读取结果为准，下表仅供参考，每次写入前必须重新读取确认。**

当前表头结构（Sheet: `6jjD9m`，最后确认于 2026-04-27）：

| 列 | 字段 | 说明 |
|---|---|---|
| A | 独立站域名 | |
| B | 商家 | |
| C | 总流量 | |
| D | Q1月度访问PV | Monthly visits |
| E | Q1月度访问UV | Monthly Unique Visitors |
| F | Top1地区 | |
| G | Top1地区流量占比 | |
| H | Direct | |
| I | Organic Search | |
| J | Paid Search | |
| K | Referrals | |
| L | Display Ads | |
| M | Social | |
| N | Email | |
| O | 品牌词 | Organic Search 下拆 |
| P | 非品牌词 | Organic Search 下拆 |
| Q | Top1 | Social 渠道 Top3 下拆 |
| R | Top2 | Social 渠道 Top3 下拆 |
| S | Top3 | Social 渠道 Top3 下拆 |

## 步骤 3：定位品牌所在行

```bash
lark-cli sheets +read \
  --url "https://bytedance.sg.larkoffice.com/sheets/IeiJsrXYQh3ZjCt2uTylT04bgxh?sheet=6jjD9m" \
  --range "6jjD9m!A1:B50"
```

扫描 A 列，找到目标域名对应的行号。

## 步骤 4：从 PDF 提取数据

读取 PDF 对应页面，按字段映射提取：

| 字段 | PDF 页面 | 提取位置 |
|---|---|---|
| Monthly visits (PV) | Traffic & Engagement | Engagement overview → Monthly visits |
| Monthly Unique Visitors (UV) | Traffic & Engagement | Engagement overview → Monthly Unique Visitors |
| Top1 地区 | Geography | Top Countries 第 1 行 Country |
| Top1 地区占比 | Geography | Top Countries 第 1 行 Traffic Share |
| Direct / Organic / Paid / Referrals / Display / Social / Email | Marketing Channels | Channels overview 各渠道百分比 |
| 品牌词 / 非品牌词 | Marketing Channels | Organic Search → Branded vs. non-branded |
| Social Top1/2/3 | Social | Social traffic 各平台占比（取前三名） |

## 步骤 5：写入数据

```bash
lark-cli sheets +write \
  --url "https://bytedance.sg.larkoffice.com/sheets/IeiJsrXYQh3ZjCt2uTylT04bgxh?sheet=6jjD9m" \
  --range "6jjD9m!E{row}:T{row}" \
  --values '[[PV, UV, "地区名", 地区占比, Direct, Organic, Paid, Referrals, Display, Social, Email, 品牌词, 非品牌词, "平台1 XX%", "平台2 XX%", "平台3 XX%"]]'
```

### 数据格式规范

| 类型 | 格式 | 示例 |
|---|---|---|
| 访问量（PV/UV）| 整数 | `764817` |
| 地区名 | 字符串 | `"United States"` |
| 百分比（占比） | 小数数值 | `0.8096`（不要写字符串 `"80.96%"`）|
| Social Top 平台 | `"平台名 XX%"`（取整，无小数）| `"Facebook 71%"` |

### 示例（goodamerican.com，行 7）

```bash
lark-cli sheets +write \
  --url "https://bytedance.sg.larkoffice.com/sheets/IeiJsrXYQh3ZjCt2uTylT04bgxh?sheet=6jjD9m" \
  --range "6jjD9m!E7:T7" \
  --values '[[764817, 441681, "United States", 0.8096, 0.4318, 0.1635, 0.1979, 0.0247, 0.0081, 0.1736, 0.0005, 0.78, 0.22, "Facebook 71%", "Instagram 17%", "Pinterest 11%"]]'
```

## 注意事项

- 百分比一律写为小数数值（`0.4318`），**不要写字符串**（`"43.18%"`）
- Social Top 平台名 + 整数百分比，格式 `"Facebook 71%"`
- 每次写入前必须先读表头确认列位置
- range 格式必须含终点，如 `6jjD9m!E7:T7`，不可写 `6jjD9m!E7`
