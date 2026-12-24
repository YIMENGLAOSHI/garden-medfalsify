# J1 医学主张证伪协议（FLORA 模式的医学推广） · 千界花园（J 系）


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Python` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-medfalsify/commits/main) · **千界花园 J1 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

AI 提议「干预 X 改善结局 Y」的临床/机制主张，必须与**匹配文献零模型**对照：同一结局词、同一研究类型过滤、干预词替换为预注册词表中的同类非提议干预。本仓只产出检索构造器与协议；实际检索外协执行，判定五态入台账。

**文档**：docs/立项说明书.md、docs/数据纪律.md、docs/复用矩阵.md、templates/、ledger/。**专利**：patents/ 专利判定：不立 —— 临床文献筛分与检索策略工具存在大量现有技术；公开协议为最优

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 医学主张证伪协议（FLORA 模式的医学推广） |
| 所属体系 | 千界花园 J1 系 |
| 主语言 | Python |
| 提交 / 最近推送 | 46 次提交 / 2026-12-10 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` `ledger/` `patents/` `templates/` `tools/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 目录说明

| 目录 | 用途 |
|---|---|
| `tools/` | `pubmed_query.py`：匹配文献零模型的检索框构造器（离线可测） |
| `docs/` | 立项说明书、数据纪律、复用矩阵等治理文档 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |
| `patents/` | 专利判定说明（不立/模板/草案） |

## 复现命令

```bash
# 自测（与 CI 一致）
python3 tools/pubmed_query.py --selftest
```

未在本机验证：无。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-null-registry](https://github.com/YIMENGLAOSHI/garden-null-registry) | null 结果输出 |
| [garden-baserate](https://github.com/YIMENGLAOSHI/garden-baserate) | 基率披露强制 |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)
