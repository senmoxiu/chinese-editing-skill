# Chinese Editing Skill · 中文编辑

一个按任务加载规则的中文编辑 skill：能校对中文排版、审校文档去黑话、打磨技术说明和界面文案——**说人话、保事实、留语气、不误伤代码**，适用于所有支持 `SKILL.md` 的 Agent。

| 任务 | 管什么 |
| --- | --- |
| **排版校对** | 中西文空格、标点、数字单位、专有名词拼写，不动句子结构和语气 |
| **文档审校** | 文章、笔记、README、操作手册、报告的结构、证据与去黑话（把抽象官话换成具体名词） |
| **技术与界面文案** | 操作步骤、API 说明、按钮、真实阶段状态、三要素报错诊断与空状态，改可见文案同步提醒核查测试/文档 |

默认简体中文横排弯引号，项目既有规范优先。要求「审阅」时只给问题清单不改文件；要求「只排版」时不顺手重写语气。

## 安装

只需安装 `skills/chinese-editing/` 整个目录：

```sh
npx skills add senmoxiu/chinese-editing-skill --skill chinese-editing
```

- 默认安装到当前项目；需要全局安装时再加 `-g`。
- 只查看不安装：`npx skills add senmoxiu/chinese-editing-skill --list`。

## 使用示例

```text
只检查 README.md 的中文排版，标出位置和改法，别直接改文件。
```

```text
把这篇技术说明里的官话和抽象黑话改成直白人话，补齐前置条件和验证步骤，别改动原有数字和结论。
```

```text
改一下这条提示——后台其实只是进了队列，还不知道什么时候跑完：
“操作成功，马上完成！”
```

最后一条会改成「已提交，正在排队处理」，绝不会凭空编造「预计 3 秒完成」。

## 文件导览

- 入口规则：[SKILL.md](skills/chinese-editing/SKILL.md)
- 按需参考：[排版校对](skills/chinese-editing/references/typography.md) ｜ [文档审校](skills/chinese-editing/references/documents.md) ｜ [技术与界面文案](skills/chinese-editing/references/technical-copy.md)
- 溯源记录：[来源与取舍](skills/chinese-editing/references/sources.md)（整合自 `aaranxu`、`hankunpeng`、`hachiwar`、`Fenng` 及 `deepseek-ai/deepseek-harness` 的 `dsh-prose-standard`）

## 本地验证

```sh
python -m pip install -r requirements-dev.txt
python scripts/validate.py
python -m unittest discover -s tests -v
```

校验脚本检查元数据、无 BOM、本地链接、来源固定提交和笔记格式（不替代人工抽查模型输出质量）。

## 许可

本仓库自行编写的内容采用 [MIT License](LICENSE)，各参考来源保留原有许可。
