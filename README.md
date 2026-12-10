# GPT 免责声明腔模仿

一个把日常小事写成郑重说明的中文 Codex Skill。从原话里找一个值得过度澄清的细节，再一本正经地排除谁也没想到的推论。

## 开始使用

克隆仓库，然后把仓库目录作为 Codex 工作目录打开。

```sh
git clone https://github.com/lizhongtian123/parody-gpt-disclaimers.git
cd parody-gpt-disclaimers
```

若想在其他项目中使用，把仓库中 `.agents/skills/parody-gpt-disclaimers` 整个目录复制到用户级的 `~/.agents/skills/` 下。Windows 上的 `~` 指当前用户的主目录。[Codex 技能目录说明](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

在 Codex 提示中调用 `$parody-gpt-disclaimers`，或在桌面端选择「GPT 免责声明腔模仿」，然后附上一句要仿写的话。每次使用时都要重新选择或写出技能名。默认输出三段，也可以指定一句话，或者再次调用并让它加长上一版。

## 示例

输入

> $parody-gpt-disclaimers 我刚把泡面泡成了一锅面糊。只写一句。

输出

> 需要注意的是，这只是本次泡面的成品失去了原有条状结构，并不代表你从此失去了泡面的能力，也不代表这碗面是自愿或有计划地转型成面糊的。

查看[技能规则](.agents/skills/parody-gpt-disclaimers/SKILL.md)和[完整示例](.agents/skills/parody-gpt-disclaimers/references/examples.md)。
