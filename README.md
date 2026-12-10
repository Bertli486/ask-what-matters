# ask-what-matters

一个 Codex Skill，在你需要购物推荐、选择方案或制定个人计划时，主动问到可能改变建议的关键信息。

> **你**　500 元以内推荐个小尾巴。
>
> **Codex**　你现在有小尾巴吗？如果有，是什么型号，这次最想改善什么？

如果你说手上的小尾巴接手机总掉线，接下来会先判断断连的原因和换设备是否有帮助。如果你是第一次买，建议会围绕手机、耳机和预算展开。

## 安装

使用 Node.js 自带的 `npx` 安装到 Codex 的个人技能目录。

```sh
npx skills add Bertli486/ask-what-matters --skill ask-what-matters --agent codex --global
```

只在当前项目使用时，在项目目录中运行同一条命令，去掉 `--global`。

也可以从仓库页面选择 **Code → Download ZIP**，解压后将包含 `SKILL.md` 的文件夹命名为 `ask-what-matters`，放入用户主目录的 `.agents/skills/`。仅在当前项目使用时，放入项目目录的 `.agents/skills/`。

## 使用

在 Codex 的消息里输入 `$ask-what-matters`，然后写下你的请求。

```text
$ask-what-matters 帮我推荐一个 500 元以内的耳机小尾巴。
```

Codex 也可以在请求符合技能描述时自动选用它。有用的信息已经给齐时，它会直接给建议。如果你暂时不确定某个细节，说「先给我一个版本」就可以按明确说明的假设继续。

## 项目文件

| 路径 | 用途 |
| --- | --- |
| [`SKILL.md`](SKILL.md) | 技能入口，规定何时问、优先问什么，以及如何用答案调整建议 |
| [`agents/openai.yaml`](agents/openai.yaml) | Codex 中的显示名称、简介和示例提示词 |
| [`examples/usage.md`](examples/usage.md) | 购物、学习计划和方案选择中的提问示例 |
