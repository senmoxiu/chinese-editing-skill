# 来源与取舍

参考核查日期：2026-12-07。以下链接固定到核查时的具体提交，仅在维护、溯源或规则争议时读取，日常编辑无需打开。

本 skill 按任务重新整理了中文编辑规则，未复制上游代码或整段原文，所有示例均为本项目原创。上游仓库的许可证仅作记录，不代表本仓库拥有第三方材料授权。

## 参考项目

| 项目与固定版本 | 阅读内容 | 吸收了什么 | 没照搬什么 / 调整点 |
| --- | --- | --- | --- |
| [aaranxu/chinese-copywriting-guidelines](https://github.com/aaranxu/chinese-copywriting-guidelines/tree/d7a12dde413a35939a5a8c71e9e9777a844e7a8b)（WTFPL） | README 排版指南 | 中西文留白、全半角、名称拼写与引号选择 | 默认用弯引号，去掉过时浏览器和法规断言 |
| [hankunpeng/skills](https://github.com/hankunpeng/skills/tree/e5244b736dc34cf0d62df6814397e6f2accd2f02/skills/chinese-copywriting-linter)（MIT） | `SKILL.md` 与 `scripts/linter.py` | 区分只检查与直接修、标明位置与建议 | 不移植正则自动修复脚本（上游替换容易误伤代码字面量），不强制直角引号 |
| [hachiwar/codex-skills](https://github.com/hachiwar/codex-skills/tree/da31b67e83b53cac8a60cc417a5296e6fbbad17b/chinese-document-style)（未确认许可证） | `SKILL.md` 与 `chinese-style-guide.md` | 文档用途分层、证据约束、引用可追溯 | 仅作概念对比，不复制原文；不把正式报告语气套到笔记和博客 |
| [Fenng/tech-doc-style-chinese](https://github.com/Fenng/tech-doc-style-chinese/tree/b119d01c9bb7cd132b3c62fafdff34227c4410d1)（MIT） | `SKILL.md` 及 3 篇参考 | 技术状态语义、错误恢复、操作前提、按内容选规则 | 精简重写，不照搬长词表，不要求所有中文都按操作手册写法 |
| [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/tree/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/.agents/skills/dsh-prose-standard)（MIT） | `dsh-prose-standard/SKILL.md` | 完整命题保全、抽象黑话自查、README/Cookbook/报错必备要素、可见文案即行为、英文 UI 句首大写 | 不引入纯源码 JSDoc/代码内部注释/测试注释规范，守住本 skill「纯代码不自动触发」的边界 |

## 关键取舍说明

- **引号**：默认用弯引号“”，项目或地区习惯用「」时以项目为准，不改原文引语。
- **温度与角度**：正文默认 `30°`、`30 °C`，有明确行业/出版规范时按目标规范执行。
- **语气与硬换行**：只做排版时不重写语气、不强行合并硬换行；笔记、博客、报告、品牌文案各自保留本色。
- **不内置正则批处理脚本**：避免对代码字面量、JSON 键名和占位符造成误伤；大批量格式化需要完整语法解析器支撑时再另行评估。
