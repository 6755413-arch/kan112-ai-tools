# Kan112 AI 工具库 · 开放数据

652 个中文可访问的 AI 工具与网站，带分类、定价模式、适用场景和评测摘要。

这是 [Kan112 AI网址导航](https://www.kan112.com) 站内工具库的完整导出，每月随站点更新同步一次。

---

## 数据概览

| 项目 | 数量 |
|---|---|
| 工具条目 | **652** |
| 分类 | 8（AI对话 / AI绘画 / AI视频 / AI编程 / AI办公 / AI音频 / AI Agent / AI搜索） |
| 带完整评测摘要 | 652 条（平均 538 字） |
| 标记为官方入口 | 8 条 |
| 已停运（保留作历史记录） | 1 条 |

定价分布：

| priceModel | 含义 | 条数 |
|---|---|---|
| `freemium` | 免费额度 + 付费档 | 484 |
| `open_source` | 开源 / 可自部署 | 55 |
| `free` | 完全免费 | 47 |
| `subscription` | 纯订阅制 | 16 |
| `usage` | 按量计费 | 7 |
| `paid` | 纯付费 | 4 |
| 未标注 | — | 39 |

---

## 文件

| 文件 | 内容 |
|---|---|
| [`data/ai-tools.json`](data/ai-tools.json) | 完整数据集（1.4 MB，含评测全文） |
| [`data/ai-tools.csv`](data/ai-tools.csv) | 扁平版（1.1 MB，UTF-8 BOM，可直接 Excel 打开） |
| [`data/categories.json`](data/categories.json) | 分类定义 |

---

## 字段说明

| 字段 | 类型 | 说明 |
|---|---|---|
| `slug` | string | 唯一标识，也是站点详情页路径（`/tool/<slug>`） |
| `name` | string | 工具名 |
| `vendor` | string \| null | 开发方 / 公司 |
| `category` | string | 分类 id |
| `categoryName` | string | 分类中文名 |
| `url` | string | 官网 / 仓库地址 |
| `detailUrl` | string | 站内详情页（含完整评测、截图与参数） |
| `official` | bool | 是否已确认为官方入口 |
| `intro` | string | 一句话定位 |
| `suitableFor` | string | 适合谁用 |
| `scenarios` | string[] | 适用场景标签 |
| `freeQuota` | string \| null | 免费额度说明 |
| `price` | string \| null | 价格描述（原文措辞，非结构化） |
| `priceModel` | string \| null | 结构化定价模式，见上表 |
| `tags` | string[] | 标签 |
| `alternatives` | string[] | 同类替代品的 slug |
| `detail` | string | 评测摘要（166–1,510 字） |
| `status` | `online` \| `offline` | 采集时入口是否可用 |
| `offlineNote` | string \| null | 停运说明（仅有 `offline` 条目有值） |
| `verifiedAt` | `YYYY-MM` | 该条数据最后核对的月份 |

### 关于 `detailUrl`

每条都带一个指向 [Kan112 AI网址导航](https://www.kan112.com) 详情页的地址，那里有完整评测、界面截图和参数表。数据只是索引，详情在这边——不是硬塞链接，是让你需要更多信息时有个地方去。

### 最小可用示例

```json
{
  "slug": "sensetime-chat",
  "name": "商汤商量",
  "vendor": "商汤科技",
  "category": "chat",
  "categoryName": "AI对话",
  "url": "https://chat.sensetime.com",
  "official": true,
  "intro": "商汤的对话助手，主打日常生活问答与多模态理解，网页直接可用。",
  "suitableFor": "适合想多备一个国内对话入口、对响应速度敏感的人。",
  "scenarios": ["日常问答", "图片理解", "文案写作", "资料查询"],
  "freeQuota": "免费可用，具体额度以官网为准。",
  "price": "免费",
  "priceModel": "free",
  "tags": ["商汤", "国内可用", "对话助手"],
  "alternatives": ["doubao", "yuanbao", "wenxin"],
  "detail": "商量是商汤科技的对话助手，网页端打开即用……",
  "status": "online",
  "verifiedAt": "2026-11"
}
```

---

## 怎么用

**只要清单和分类**（跳过评测全文，体积小得多）：

```python
import json
data = json.load(open('data/ai-tools.json', encoding='utf-8'))
light = [{k: t[k] for k in ('slug', 'name', 'category', 'url', 'priceModel')}
         for t in data['tools']]
```

**按定价筛选免费可用的**：

```python
free = [t for t in data['tools']
        if t['priceModel'] in ('free', 'freemium', 'open_source')]
```

**展开分类统计**：

```python
from collections import Counter
Counter(t['categoryName'] for t in data['tools']).most_common()
```

**CSV 里多值字段用 `|` 分隔**：`scenarios`、`tags`、`alternatives` 三列是 `a|b|c` 形式。

---

## 来源与原创边界

这一点必须说清楚，否则不该被引用：

- **评测摘要（`detail`）、一句话定位（`intro`）、适用人群（`suitableFor`）为本站原创撰写**，AI 辅助整理后人工校订。
- **工具的基础元数据（名称、官网、开发方）来自公开信息与第三方资料的交叉校对**，本站做了核对与去重，但不对其原始准确性主张著作权。
- **定价与免费额度随官方政策频繁变动**，每条记录标注了最后核对月份（`verifiedAt`），引用时请连同该月份一起说明。
- 本站不做「谁更好」的排名，`detail` 只描述「什么情况下适合用哪个」。

---

## 更新节奏

每月初随站点同步一次。版本变化记录在 commit message 里。

上一期：2026-12

---

## 授权

[CC BY 4.0](LICENSE)。可以商用、可以改写、可以再分发，**署名即可**。

引用时这样写：

> 数据来源：Kan112 AI网址导航（https://www.kan112.com），645 个 AI 工具条目，2026 年 12 月版。

---

## 相关项目

- [ai-tool-health](https://github.com/6755413-arch/ai-tool-health) — 同一批站点的可用性实测报告（每月）
- [url-verdict](https://github.com/6755413-arch/url-verdict) — 俺把判定逻辑抽成的独立 CLI：三种 UA 对比，区分反爬伪装 / 真失效 / 地域边界。


---

维护者：[Kan112 AI网址导航](https://www.kan112.com)
