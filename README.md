# 医学文献带读 · Biomed Reading Tutor

用 Codex 逐节读懂一篇生物医学综述、原始研究或指南。先了解文章结构和预计用时，再按原文顺序学习。讲课时深入解释关键机制，复习时只读简明的 Markdown 笔记。

[查看技能指令](biomed-reading-tutor/SKILL.md) · [肝细胞癌笔记示例](biomed-reading-tutor/references/note-example.md) · [续读规则](biomed-reading-tutor/references/continuity.md)

## 安装到 Codex

在 Codex 中发送下面这句话。

> 请用 $skill-installer 将 https://github.com/Afei549/biomed-reading-tutor/tree/main/biomed-reading-tutor 安装到我的 Codex。

也可以下载 [仓库 ZIP](https://github.com/Afei549/biomed-reading-tutor/archive/refs/heads/main.zip)，解压后将包含 `SKILL.md` 的内层 `biomed-reading-tutor` 文件夹完整复制到 `~/.codex/skills/`。Windows 默认目录是 `%USERPROFILE%\.codex\skills\`。如果配置了 `CODEX_HOME`，请使用其下的 `skills` 目录。

安装后在新对话中输入 `$biomed-reading-tutor`。如未识别，请重启 Codex。

## 开始学习

附上有权使用的 PDF，或提供 Codex 可读取的文件路径。每次选择一篇。

**第一次读**

> $biomed-reading-tutor 带我精读这篇肝癌综述。我有医学科研基础，先介绍全文结构和预计学习时间，再讲第一节。

**读到一张不理解的机制图**

> $biomed-reading-tutor 暂停正文，结合图注和上下文带我读 Figure 2。先讲读图顺序，再解释哪些结论还需要原始研究支持。

**下次继续**

> $biomed-reading-tutor 请读取学习记录目录中的进度.md，从上次停下来的地方继续。

**只整理笔记**

> $biomed-reading-tutor 把已学内容按知识关系整理成 Markdown，保留核心机制和原文出处，不推进阅读位置。

## 学习记录

- **文献笔记**按主题整理可复用的观点、必要机制、证据边界与出处。默认不堆叠精细统计量和课堂问答。
- **进度记录**只记已讲范围、下一处原文定位和必要的理解问题。讲过不等于已经掌握。换会话或设备后，需提供可访问的进度文件和原文。
- 如只想在对话里学习，可说明“本次不写文件”。

## 适用范围

技能提供教学指令和笔记示例。PDF 阅读、图像查看和联网查证由当前 Codex 环境提供。扫描件、缺失的补充材料和付费全文可能限制核对范围。示例为部分章节的学习笔记，仓库不提供论文 PDF。医学内容用于学习与科研讨论，临床决策需核对适用指南和原始证据。
