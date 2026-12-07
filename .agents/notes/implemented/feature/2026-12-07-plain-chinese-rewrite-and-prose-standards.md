# Agent Note: 去官话重写与融合 dsh-prose-standard 核心规则

Status: implemented

## Problem

原版 `chinese-editing` 的边界意识和事实保真底线扎实，但通篇采用防御性法条腔和密集长段落（例如大量免责句、抽象名词和缺少正反例对照），导致本身要求写清楚中文的 skill 自己读起来晦涩生硬。同时，技术文档审校和界面文案缺少来自 DeepSeek Harness `dsh-prose-standard` 的三项实用规范：技术载体必备要素、抽象黑话替换自查、以及「可见文案即行为」的联动验证原则。

## Decision

在保留全部原有硬底线（保事实、保确定度、保技术字面量与占位符、区分只读审阅与授权改写、尊重项目既有风格）的前提下：

1. 全量以直白短句和「改前 / 改后」样例重写 `SKILL.md`、`README.md` 及 `references/{typography,documents,technical-copy,sources}.md`，删去多余免责腔与翻译腔。
2. 将 `dsh-prose-standard` 的三项可迁移精华融入对应参考文档：
   - `documents.md`：增加抽象黑话替换表（契约/边界/形态/表面/载体等 → 具体对象）与 README / Cookbook 必备要素清单；
   - `technical-copy.md`：增加报错诊断三要素、操作手册四要素、可见文案即行为原则与英文 UI 句首大写规则。
3. 刻意不吸收 `dsh-prose-standard` 中面向纯源码的 JSDoc、代码内部注释和测试注释规则，维持本 skill「不因纯代码任务自动触发」的清晰边界。
4. 在 `sources.md` 固定 `deepseek-ai/deepseek-harness` 提交 SHA，并将 `scripts/validate.py` 的固定来源校验数由 4 更新为 5。

## Alternatives considered

- **把 `dsh-prose-standard` 整篇搬进本 skill**：涵盖面最全，但会引入大量源码注释、生成目录和仓库门禁耦合，破坏 `chinese-editing` 面向自然语言与产品文档的触发边界。
- **另建一个独立的 `prose-standard` skill，不改本仓库**：免去修改成本，但会与 `chinese-editing` 在命题保全、文档审校和界面文案上严重重叠，且原版生硬官话问题得不到解决。
- **只追加三项新规则、不重写旧文风**：改动最小，但新旧段落腔调割裂，核心可读性痛点依然存在。

## Consequences

- **收益**：`SKILL.md` 与 3 篇参考文档更短、更直接，新增正反例与黑话替换表能直接改善模型输出质量，同时守住「不越界碰代码」的定位。
- **代价**：来源固定版本增至 5 个，后续维护需同步关注 `dsh-prose-standard` 上游变化；无自动文本质量评分器，文案效果仍需结合真实任务抽检。
