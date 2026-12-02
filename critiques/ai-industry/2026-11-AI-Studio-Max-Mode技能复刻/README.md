---
date: 2026-11-28
kind: report
domains: [ai-industry]
visibility: public
tags:
  - Agent Skill
  - Max Mode
  - AI Studio
  - 闭环验证
  - 许愿式编程
---

# 把 AI Studio 的 Max Mode 复刻成 skill：让 Agent 交活前，先看一眼页面

> 阅读版见 [index.html](./index.html)；站点版见 [openmylife.xyz/articles/ai/aistudio-max-mode-skill.html](https://openmylife.xyz/articles/ai/aistudio-max-mode-skill.html)。

- **对象**：Google AI Studio（Gemini）里的 Max Mode 工作流，以及照它的公开说明复刻的一套 Agent skill
- **窗口**：复刻版 SKILL.md v2.0.0，2026-11-24
- **核心判断**：把「编译通过就算完成」换成「跑过了才算」。六个阶段各自带一道门禁——制定验收计划（路径与正常 / 空 / 报错 / 响应式状态）→ 纯逻辑单测（规则、状态、校验从 UI 拆出，node:test 覆盖边界）→ 一次完整实现（不留占位）→ 真实浏览器巡检（无头 Chromium、DOM 快照、截图与控制台）→ 设计师视角评审（按 High / Medium / Low 列 Top 3–5 缺陷）→ 定向修复与复检（只改缺陷，门禁全部重跑）
- **方法**：读 AI Studio Max Mode 的公开说明，按阶段、产物、门禁三层结构重写为中文 SKILL.md，并配上触发词（max mode / 深度验证 / 闭环交付 / 真实浏览器巡检 / 严格评审）
- **已知存疑**：复刻版**尚未实测**，阶段衔接、门禁强度与边界场景都可能在首次真跑时暴露问题；与 Google 无关联，也不是官方版本，Max Mode 的定义以官方说明为准
- **版本**：自包含单页 HTML（六阶段流图、门禁说明与两个入口链接）
- **状态**：public（早期复刻版，尚未实测）
- **利益相关**：无商业合作；引用的 Google 产品描述版权归 Google 所有
- **入口**：在线页 <https://openmylife.xyz/skill/aistudio-max-mode-skill/> ｜ 仓库 <https://github.com/muamu/aistudio-max-mode-skills>
