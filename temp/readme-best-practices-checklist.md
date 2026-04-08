# README Best Practices Checklist

> 基于 [VoxCPM](https://github.com/OpenBMB/VoxCPM)、[EdgeClaw](https://github.com/OpenBMB/EdgeClaw)、[MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o) 三个仓库的实践总结。
>
> 适用于 GitHub README 和 HuggingFace Model Card。

---

## 一、README 的核心目标

一个好的 README 需要在 **30 秒内** 回答访问者的三个问题：

1. **这是什么？** → 项目定位 + 一句话描述
2. **为什么选它？** → 差异化亮点 + 对比表
3. **怎么用？** → 最短路径跑通第一个 demo

---

## 二、GitHub README Checklist

### 第一屏（首屏黄金区域）

用户打开 README 后 **不滚动** 能看到的内容，决定了他们是否继续阅读。

- [ ] **项目名称 + 一句话定位**
  - 用 `<h2 align="center">` 居中标题
  - 标题即功能描述，不要只写项目名（好：`VoxCPM2: Tokenizer-Free TTS for Multilingual Speech Generation`；坏：`VoxCPM`）

- [ ] **语言切换**
  - 中英双语 README 互链（`English | 中文`）

- [ ] **徽章区（Badges）**
  - 第一行：功能入口（Project Page / Demo / Docs / HuggingFace / ModelScope）
  - 第二行：仓库状态（License / Stars / Issues / Forks）
  - 保持 2 行以内，不要堆太多

- [ ] **项目 Logo / Banner**
  - 有辨识度的 logo 或架构图
  - 宽度控制在 35%-50%，居中

- [ ] **社区入口**
  - Discord / 飞书 / 微信群 链接，带图标

- [ ] **一段话项目描述**
  - 2-3 句话说清楚「是什么」+「核心技术特点」+「最新版本亮点」
  - 加粗关键词（模型大小、训练数据量、支持语言数等数字）

### Highlights（核心卖点）

- [ ] **特性列表**
  - 每个特性一行，带 emoji 前缀统一风格
  - 先功能后技术：用户关心「能做什么」>「怎么做的」
  - 控制在 6-10 条，太多反而失焦

- [ ] **特性对比表**（重要）
  - 与同类项目的功能矩阵对比（✅ / ❌ 直观）
  - 参考 EdgeClaw 的「OpenClaw vs Claude Code vs EdgeClaw」
  - 只对比有差异化优势的维度，不要列自己弱的项

### News / 动态

- [ ] **置顶标记**
  - 最重要的条目用 `> 📌 Pinned` 引用块高亮
  - 参考 MiniCPM-o 的 `📌 Pinned` + `> [!NOTE]`

- [ ] **时间倒序**
  - 最新在最上面，每条带日期 `[YYYY.MM]`
  - 超过 5 条的旧消息用 `<details>` 折叠

- [ ] **每条带链接**
  - 关联 权重 / 文档 / Demo / 论文 等快速入口

### Demo / 效果展示

- [ ] **在线体验入口**（如有）
  - 用引用块突出：`> **Try it now:** [Live Playground](link)`

- [ ] **效果媒体**
  - 视频 Demo（`<video>` 标签）—— 最有说服力
  - 或 GIF / 截图展示 UI / 输出效果
  - TTS 类项目：音频试听表格（按能力分类）
  - 视觉类项目：输入/输出对比图

### Agent-Friendly Quick Deploy（AI 编程助手一键部署）

> 随着 AI Coding Agent（Cursor、Claude Code 等）的普及，README 不仅是给人看的，也是给 Agent 看的。
> 放在 Demo 之后、TOC 之前，作为「懒人版快速安装」的最前入口。

- [ ] **一行 prompt 部署**
  - 提供一段可粘贴到 Coding Agent 的 prompt，附上 README raw URL
  - Agent 阅读 README 后自动完成安装、模型下载、环境搭建
  - 示例：`Read the docs and deploy XXX for me\nhttps://raw.githubusercontent.com/.../README.md`
- [ ] **引导从 HuggingFace / ModelScope 下载**
  - README 中的模型链接对 Agent 可解析，带动模型下载量

### 目录（TOC）

- [ ] **完整目录索引**
  - 列出所有一级章节，带锚点链接
  - 新增/删除章节后同步更新

### Quick Start（快速开始）

这是 README 中 **最重要的章节**，决定了用户能否在 5 分钟内跑通。

> ⚠️ **排序原则：按上手难度从低到高排列。** 门槛最低的方式放最前面，让用户以最短路径体验到产品价值。
>
> 推荐顺序：**在线 Demo → Web Demo → pip install + 最小示例 → CLI → 生产部署**

- [ ] **安装命令**
  - 一行 `pip install xxx` 或 `npm install xxx`
  - 明确列出环境要求（Python / CUDA / OS 版本）

- [ ] **硬件需求表**
  - 按模型/配置列出：参数量、显存/内存、推荐硬件
  - 使用消费级硬件命名（RTX 4060 而非 A100）

- [ ] **安装验证**
  - 一行命令验证安装成功
  - `python -c "import xxx; print('OK')"` 这种

- [ ] **Web Demo 优先放置**（重要）
  - clone → install → launch 三步走的 Web Demo 应排在 Python API 之前
  - 用户无需理解 API 就能体验全部功能
  - 同时附上在线 Playground 链接

- [ ] **最小可运行示例**
  - 复制即可运行的完整代码（不要省略 import）
  - **无 Bug**：仔细检查逗号、引号、变量名
  - 示例代码产出可感知的结果（生成文件、打印输出）

- [ ] **多场景示例**
  - 按核心功能分节，每节一个完整示例
  - 重要功能直接展示，不要折叠
  - 次要/进阶功能可用 `<details>` 折叠

- [ ] **CLI 用法**（如有）
  - 覆盖所有主要功能的命令示例
  - 加 `--help` 提示

- [ ] **生产部署方案**（如有）
  - 高性能推理引擎（如 vLLM、TGI 等）
  - API Server（FastAPI / gRPC 等）
- [ ] **Docker 部署教程**（如有）
  - 提供官方 Dockerfile 或 Docker Compose
  - 一行 `docker run` 命令即可启动服务
  - 说明 GPU 透传（`--gpus all`）、端口映射、模型挂载路径

- [ ] **FAQ / 常见问题**
  - 3-5 个最高频的问题（安装失败、显存不足、效果调优等）
  - 折叠式 `<details>` 不占空间

### Models / 模型

- [ ] **版本对比表**
  - 所有版本横向对比：参数量、能力、性能、显存、下载链接
  - 标注当前推荐版本（🟢 Latest）
  - 下载链接同时提供 HuggingFace + ModelScope（国内可访问）

- [ ] **架构简介**（可选）
  - 架构图 + 2-3 句文字描述
  - 详细内容链接到文档/论文

### Performance / 评测

- [ ] **亮点摘要**（折叠区之前）
  - 3-5 行文字总结关键结论
  - 用户不展开也能了解大致水平

- [ ] **Benchmark 表格**
  - 大量数据用 `<details>` 折叠
  - 表格内加粗最佳结果
  - 注明评测条件（模型版本、硬件、评测集版本）

### Fine-tuning / 微调（如适用）

- [ ] **支持的微调方式**
  - SFT / LoRA / QLoRA 等
  - 最小数据量要求

- [ ] **命令示例**
  - 完整的训练命令
  - 链接到详细微调文档

### Documentation / 文档（分布式，不单独设章节）

> 不建议单独设立 `## Documentation` 章节。文档链接应分布在各相关章节中，让用户在上下文中直接跳转，而非集中到一处。

- [ ] **首屏 Badge 区放文档站入口**
  - ReadTheDocs / GitBook 等文档站链接作为 Badge
- [ ] **每个章节末尾附上下文链接**
  - Quick Start 末尾链接到完整文档
  - Fine-tuning 末尾链接到微调指南
  - 格式：`> **Full guide →** [链接](url)`

### Ecosystem / 生态

- [ ] **社区项目表格**
  - 项目名 + 简介 + GitHub Stars 徽章
  - 注明「社区项目，非官方维护」
  - 鼓励贡献：「Built something cool? Open an issue to add it!」

### Contributing / 贡献

- [ ] **贡献流程**
  - Fork → Branch → Commit → PR 基本步骤
  - Issues 链接
  - 或链接到独立的 `CONTRIBUTING.md`

### Roadmap / 路线图（可选但推荐）

> 给开发者一个信号：项目在持续迭代，不会烂尾。

- [ ] **未来方向清单**
  - 3-5 项待开发功能，用 `- [ ]` checkbox 格式
  - 可包含技术挑战预告、下个版本特性、社区呼声最高的需求
- [ ] **引导社区参与**
  - 附 Issue 链接，鼓励提 feature request
  - 表明「根据社区需求确定优先级」的态度
- [ ] **放在 Contributing 之后、Risks 之前**

### 其他必备章节

- [ ] **Risks & Limitations**（风险与局限）
  - 诚实列出已知不足和使用限制
  - 伦理风险提示（声音克隆/深度伪造等场景）

- [ ] **Citation / 引用**
  - BibTeX 格式，可直接复制
  - 技术报告 + GitHub 仓库两条

- [ ] **License / 许可证**
  - 明确声明协议（Apache-2.0 / MIT 等）
  - 是否允许商用

- [ ] **Acknowledgments / 致谢**
  - 依赖的关键项目/技术
  - 社区贡献者

- [ ] **Institutions / 机构**
  - 带 logo 的机构链接

- [ ] **Star History**（可选）
  - `star-history.com` 的 SVG 图表

---

## 三、HuggingFace Model Card 额外项

HF Model Card 和 GitHub README 有重叠，但侧重不同：HF 用户更关心「怎么加载模型」而非「怎么 clone 仓库」。

### HF 专有内容

- [ ] **Model Card Metadata**（YAML Front Matter）
  ```yaml
  language: [en, zh, ja, ...]
  license: apache-2.0
  tags: [tts, speech-synthesis, multilingual, ...]
  pipeline_tag: text-to-speech
  library_name: transformers  # 或自定义
  ```

- [ ] **模型加载代码**（HF 风格）
  ```python
  from transformers import AutoModel  # 或自定义
  model = AutoModel.from_pretrained("openbmb/VoxCPM2")
  ```

- [ ] **推理代码**
  - 直接可运行的端到端示例
  - 使用 HF 的 model id（而非本地路径）

- [ ] **量化版本链接**
  - int4 / int8 / GGUF / AWQ 等变体
  - 各版本显存对比

- [ ] **Spaces Demo 链接**
  - 指向 HuggingFace Spaces 的在线 Demo

- [ ] **训练细节**（可选）
  - 训练数据规模、硬件、超参数
  - 训练曲线（如有）

- [ ] **评测结果表格**
  - 同 GitHub，但可以更简洁（只放关键指标）

### HF vs GitHub 差异处理

| 内容 | GitHub README | HF Model Card |
|------|:---:|:---:|
| 安装 (`pip install`) | ✅ 详细 | ✅ 简要 |
| git clone + 本地开发 | ✅ 详细 | ❌ 不需要 |
| `from_pretrained` 加载 | ✅ 简要 | ✅ 详细 |
| CLI 工具 | ✅ 详细 | ❌ 不需要 |
| Web Demo 本地部署 | ✅ 详细 | ❌ 链接到 Spaces |
| Fine-tuning | ✅ 详细 | ✅ 简要 + 链接 |
| Ecosystem / Contributing | ✅ 详细 | ❌ 不需要 |
| Model Card Metadata | ❌ 不需要 | ✅ 必须 |
| 量化变体 | ✅ 链接 | ✅ 详细 |

---

## 四、格式与质量检查

### 代码质量

- [ ] **所有代码示例可直接运行**
  - 无语法错误（缺逗号、未关闭括号等）
  - import 完整，变量有定义
  - 路径使用占位符而非硬编码

- [ ] **无拼写错误**
  - 代码注释中的英文单词
  - 项目名、技术术语拼写

### HTML 标签

- [ ] **`<details>` + `<summary>` 成对出现**
- [ ] **标签正确闭合**
- [ ] **嵌套层级正确**

### Markdown 格式

- [ ] **表格对齐渲染正确**
  - 在 GitHub 预览中检查表格是否正常显示
- [ ] **链接全部有效**
  - 内部锚点链接（TOC）
  - 外部链接（文档站、HF、论文）
- [ ] **图片全部可加载**
  - 使用相对路径 `assets/xxx.png`
  - 或 CDN 链接

### 中英文同步

- [ ] **两个文件结构一致**
- [ ] **新增/删除内容两边同步**
- [ ] **术语翻译统一**
  - 维护一个术语对照表（如 Ultimate Cloning ↔ 极致克隆）

---

## 五、折叠策略

什么该折叠，什么不该折叠：

| 内容类型 | 折叠？ | 理由 |
|----------|:---:|------|
| 核心功能代码示例 | ❌ | 用户最需要看到的 |
| 核心特性列表 | ❌ | 首屏卖点 |
| 特性对比表 | ❌ | 决策依据 |
| 硬件需求 | ❌ | 用户首要关心 |
| 语言列表（<30项） | ❌ | 内容短，折叠增加点击成本 |
| 大量 benchmark 数据 | ✅ | 数据量大，非所有人关心 |
| 旧版 News（>5条） | ✅ | 时效性低 |
| FAQ | ✅ | 按需查看 |
| 进阶/次要功能示例 | ✅ | 避免 Quick Start 过长 |
| 详细架构说明 | ✅ | 链接到文档即可 |

---

## 六、一句话总结

> **好的 README = 30 秒看懂定位 + 5 分钟跑通 Demo + 按需深入细节。**
>
> 把自己当成第一次看到这个项目的开发者，从头到尾读一遍——
> 每次想「这是什么意思？」「接下来该干嘛？」的地方，就是需要优化的地方。
