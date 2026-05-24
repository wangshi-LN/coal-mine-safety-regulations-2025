# 煤矿安全规程（2025修订）

本仓库整理《煤矿安全规程》2025年修订文本，提供 Markdown、纯文本和结构化 JSON，方便检索、引用、全文搜索、程序处理和二次排版。

> （2025年7月7日经应急管理部第17次部务会议修订通过；2025年7月24日应急管理部令第17号公布；自2026年2月1日起施行）

## 文件

| 文件 | 用途 |
| --- | --- |
| `煤矿安全规程_2025.md` | 规整排版版，适合阅读、引用和网页发布 |
| `data/coal_mine_safety_regulations_2025.txt` | 纯文本版，适合全文检索 |
| `data/coal_mine_safety_regulations_2025.json` | 按条文拆分的结构化数据，适合程序调用 |
| `source/table_ocr_raw.json` | 表格图片 OCR 原始结果，便于复核 |
| `source/extraction-notes.md` | 整理、OCR 和校验说明 |

## 基本信息

| 项目 | 内容 |
| --- | --- |
| 名称 | 煤矿安全规程 |
| 版本 | 2025年修订 |
| 公布机关 | 中华人民共和国应急管理部 |
| 文号 | 应急管理部令第17号 |
| 修订通过日期 | 2025-07-07 |
| 公布日期 | 2025-07-24 |
| 施行日期 | 2026-02-01 |
| 解释机关 | 国家矿山安全监察局 |
| 条文数量 | 777条 |

## 使用方式

全文阅读优先使用 `煤矿安全规程_2025.md`。

程序处理可读取 `data/coal_mine_safety_regulations_2025.json`：

```json
{
  "metadata": {
    "title": "煤矿安全规程",
    "version_year": 2025
  },
  "articles": [
    {
      "article_number": "第一条",
      "body_markdown": "..."
    }
  ]
}
```

全文搜索可直接使用 `data/coal_mine_safety_regulations_2025.txt`，或在 GitHub 中搜索关键词。

## 检索关键词

煤矿安全规程、煤矿安全规程2025、应急管理部令第17号、国家矿山安全监察局、煤矿安全生产、煤矿规程、China coal mine safety regulations、coal mine safety rules.

## 质量说明

本版本由 PDF 文本提取、发布文本整理、表格图片 OCR、公式 LaTeX 重排和人工复核生成。表格内容已从图片 OCR 为 Markdown 表格，公式已尽量转换为 LaTeX。

由于 OCR 和人工整理都可能存在残余误差，正式执法、合规、出版或工程决策请以官方公布文本为准。发现问题欢迎提交 issue 或 pull request。

## 许可

本仓库对整理、排版、结构化和校验成果采用 CC0-1.0 方式贡献给公共领域，便于自由复制、检索、转换和复用。官方法规文本本身请遵循其原始发布规则。
