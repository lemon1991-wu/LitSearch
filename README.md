# LitSearch Agent · AI 文献挖掘工具

> 🔬 AI 驱动的文献检索、筛选、摘要与趋势分析工具 — 开源单文件版

<!-- shields -->
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-blue)](https://github.com)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Version](https://img.shields.io/badge/version-v2.0-brightgreen)](https://github.com)

---

## ✨ 功能特性

### 📡 多数据源检索
- **NCBI PubMed** — 生物医学文献核心数据库
- **bioRxiv / medRxiv** — 预印本文献（最新研究）
- **Crossref** — 跨出版社学术文献索引
- **OpenAlex** — 开放学术图谱数据

### 🤖 AI 智能处理
- **重点文献筛选** — 基于关键词与文献指标自动标记高相关性文章
- **中文摘要撰写** — AI 自动为每篇文献生成中文摘要
- **技术趋势总结** — 智能分析并提炼领域研究趋势
- **Excel 标题翻译** — 批量将英文标题翻译为中文

### 🔧 灵活查询
- **日期跨度模式** — 检索指定年份范围内的所有文献
- **单日模式** — 精确查找某一天的最新文献
- **每周模式** — 按周统计某月每周的文献产出
- **每月模式** — 汇总某月所有文献
- **自定义范围** — 自由选择任意日期区间

### 📊 输出与导出
- **Excel 导出** — 一键将检索结果导出为 xlsx 文件（支持 SheetJS）
- **多格式报告** — 自动生成带摘要和趋势分析的完整报告
- **多语言支持** — 全中文界面

---

## 🚀 快速开始

### 环境要求

| 依赖 | 说明 |
|------|------|
| **AI API Key** | 支持 DeepSeek / OpenAI / 月之暗面 / 智谱 AI / 阿里通义 / Groq 等 |
| **网络环境** | 可访问 PubMed、bioRxiv、Crossref、OpenAlex 等数据源 |
| **浏览器** | Chrome、Edge、Firefox、Safari 等现代浏览器 |

### 使用步骤

#### 第一步：获取 AI API Key

本工具支持多种 AI 服务商，请根据您的需求选择：

| 服务商 | 获取地址 | 说明 |
|--------|----------|------|
| DeepSeek | [platform.deepseek.com](https://platform.deepseek.com) | ⭐ 推荐，便宜快速 |
| OpenAI | [platform.openai.com](https://platform.openai.com) | GPT 系列模型 |
| 智谱 AI | [open.bigmodel.cn](https://open.bigmodel.cn) | GLM 系列模型 |
| 阿里通义 | [qwen.ai](https://qwen.ai) | Qwen 系列模型 |
| 月之暗面 | [platform.moonshot.cn](https://platform.moonshot.cn) | Kimi 模型 |
| Groq | [console.groq.com](https://console.groq.com) | 极速推理 |

> 💡 **提示**：DeepSeek 是目前性价比最高的选择，新用户有赠送额度。

#### 第二步：打开工具

**方法一：直接双击打开**
```
下载 litsearch-agent-v2.html 文件
双击文件，用浏览器打开即可使用
```

**方法二：本地服务器（可选）**
```bash
# 如果遇到浏览器安全限制，可以使用本地服务器
npx http-server . -p 8080
# 然后访问 http://localhost:8080/litsearch-agent-v2.html
```

#### 第三步：配置 AI

1. 选择 AI 服务商（如 DeepSeek）
2. 选择模型（如 DeepSeek V4 Flash）
3. 输入您的 API Key
4. 选择需要开启的 AI 处理任务（筛选摘要 / 中文摘要 / 趋势总结 / Excel翻译）

#### 第四步：设置检索参数

1. 输入检索关键词（支持 PubMed 语法，如 `single cell RNA-seq AND cancer immunotherapy`）
2. 选择数据来源（PubMed、bioRxiv 等）
3. 设置日期范围和每源最大数量
4. 点击 **🔍 Search Literature** 开始检索

#### 第五步：导出结果

- 点击 **📥 导出 Excel** 下载完整检索结果
- 点击 **📄 生成报告** 获取带摘要和趋势分析的完整报告

---

## 📖 使用示例

### 示例 1：检索肿瘤免疫相关文献

```
关键词：cancer immunotherapy AND PD-1
时间范围：2023-2026
数据源：PubMed + bioRxiv
每源最大：50
```

### 示例 2：追踪单细胞测序最新研究

```
关键词：single cell RNA sequencing
时间范围：近一个月（单日模式）
数据源：bioRxiv
每源最大：30
```

---

## 🔧 高级功能

### 布尔检索语法

| 语法 | 说明 | 示例 |
|------|------|------|
| `AND` | 同时包含 | `cancer AND therapy` |
| `OR` | 包含其一 | `cancer OR tumor` |
| `NOT` | 排除 | `cancer NOT mouse` |
| `( )` | 分组优先 | `(cancer OR tumor) AND therapy` |

### 自定义模型配置

如需使用未在列表中的模型：

1. 选择服务商后，选择 **✏️ 自定义输入...**
2. 直接输入模型名称（如 `gpt-4-turbo`）
3. 工具会自动尝试使用该模型

---

## ⚠️ 注意事项

1. **API Key 安全**：请勿将您的 API Key 上传到任何公开场所
2. **数据引用**：使用本工具检索的文献时，请自行核实并遵循各数据库的引用规范
3. **AI 摘要**：AI 生成的摘要仅供参考，请以原始文献为准
4. **网络访问**：部分数据源（如 bioRxiv）在部分地区可能需要代理

---

## 📄 许可证

本项目基于 [MIT License](LICENSE) 开源。

- ✅ 可免费使用和修改
- ✅ 可用于商业项目
- ⚠️ 必须保留原作者署名

**原创作者：吴磊 (Wu Lei)**
- 生物信息学与分子生物学研究者
- 版权所有 © 2024-2026 吴磊

---

## 🙏 致谢

- [SheetJS](https://sheetjs.com/) — Excel 文件处理
- [Google Fonts](https://fonts.google.com/) — 字体支持
- 各数据提供方：NCBI PubMed、bioRxiv、Crossref、OpenAlex
