# VoxCPM README 优化 Checklist

> 参考仓库：[EdgeClaw](https://github.com/OpenBMB/EdgeClaw)、[MiniCPM-o](https://github.com/openbmb/MiniCPM-o)
>
> 涉及文件：`README.md`（英文）、`README_zh.md`（中文），两边需保持同步修改。

---

## P0 — 必须修复（代码/渲染 Bug）

- [x] **修复 Python API 示例缺少逗号**
  - 文件：`README.md` / `README_zh.md`
  - `"openbmb/VoxCPM2"` 后缺少 `,`，用户复制代码会直接 `SyntaxError`
  - ✅ 已修复

- [x] **修复 `<summary>` 缺少 `<details>` 包裹**
  - 文件：`README.md` / `README_zh.md`
  - 语言列表区域的 `<summary>` 标签未被 `<details>` 包裹
  - ✅ 已修复

- [x] **修复拼写错误 `simliarity` → `similarity`**
  - `README.md` 中有 2 处（Ultimate Cloning 代码注释 + CLI 注释）
  - `README_zh.md` 无此英文注释
  - ✅ 已修复

---

## P1 — 重要改进（用户体验核心）

- [x] **添加 Demo 效果展示区**
  - 位置：News 之后、Contents 之前
  - 包含在线 Playground 链接 + 各能力试听表格 + 视频占位 HTML 注释
  - ✅ 已添加（EN + ZH）

- [x] **添加硬件需求表**
  - 位置：Installation 部分，环境要求之后
  - 列出 VoxCPM2 / 1.5 / 0.5B 的显存需求和推荐 GPU
  - ✅ 已添加（EN + ZH）

- [x] **添加与其他 TTS 系统的特性对比表**
  - 位置：Highlights 之后
  - 对比 VoxCPM2 vs CosyVoice2 vs F5-TTS vs Fish Audio S2
  - ✅ 已添加（EN + ZH）

- [x] **添加安装验证步骤**
  - 位置：`pip install voxcpm` 之后
  - 一行 Python 命令验证安装成功
  - ✅ 已添加（EN + ZH）

---

## P2 — 体验提升（降低门槛）

- [x] **性能评测添加亮点摘要**
  - 位置：Performance 章节开头，折叠区之前
  - 4 条关键结论文字摘要
  - ✅ 已添加（EN + ZH）

- [x] **补全 Web Demo 使用步骤**
  - 增加 git clone / pip install / 首次启动提示
  - ✅ 已补全（EN + ZH）

- [x] **添加内联 FAQ（5 个高频问题）**
  - 位置：Quick Start 末尾（Production Deployment 之后）
  - 折叠式 FAQ：CUDA 版本、显存、参考音频、MPS/CPU、调参
  - ✅ 已添加（EN + ZH）

- [x] **News 部分加置顶标记**
  - VoxCPM2 发布条目增加 `📌 Pinned` / `📌 置顶` 引用块
  - ✅ 已添加（EN + ZH）

---

## P3 — 锦上添花（社区建设 & 细节）

- [x] **添加 Contributing / 贡献指南**
  - 位置：Ecosystem 之后、Risks 之前
  - 5 步工作流 + Issues 链接
  - ✅ 已添加（EN + ZH）

- [x] **添加 License / Stars / Issues / Forks 徽章**
  - 位置：顶部 badge 区域新增一行
  - ✅ 已添加（EN + ZH）

- [x] **生态项目添加 GitHub Stars 徽章**
  - Ecosystem 表格每行末尾增加 shields.io stars 徽章
  - ✅ 已添加（EN + ZH）

- [ ] **添加 Docker 一键部署方案**
  - 待确认是否已有 Docker 镜像，如有则补充

- [ ] **中英文 README 最终同步检查**
  - 所有修改完成后做一次完整 diff 对比

---

## 待后续补充（需要额外素材）

- [ ] Demo 区添加实际视频/截图（需录制 Web Demo 或准备音频文件）
- [ ] Docker 部署方案（需构建 Docker 镜像）

---

## 修改记录

| 日期 | 修改项 | 操作人 | 备注 |
|------|--------|--------|------|
| 2026-04-07 | P0 全部 + P1 全部 + P2 全部 + P3 大部分 | AI | 首轮全量优化 |
