# make-knowledge-cards

`make-knowledge-cards` 是一个可开源的 Codex Skill，用于把用户粘贴的文章或本地 Markdown/TXT 文件提炼成便于理解和复习的知识卡片。

## 项目解决什么问题

长文章往往包含重复表述、次要细节和多个相互交织的观点，直接复习效率较低。本项目帮助用户：

- 从原文中识别真正重要的知识；
- 将复杂内容拆成“一张卡片一个知识点”；
- 合并重复观点，减少无效记忆；
- 严格依据原文生成内容，避免补充原文没有的信息；
- 根据信息量决定卡片数量，不为达到数量要求而凑内容。

## 主要功能

- 支持直接粘贴文章；
- 支持读取本地 `.md` 和 `.txt` 文件；
- 通常生成 5–8 张知识卡片；
- 原文信息不足时生成少于 5 张，并明确说明原因；
- 每张卡片包含：
  - 标题；
  - 核心知识；
  - 简明解释；
  - 原文中的例子，或完全可以根据原文回答的自测问题；
- 自动合并重复内容，并按便于学习的顺序排列卡片；
- 默认使用原文的主要语言输出。

当前不支持网页抓取、PDF、Anki 导出和图形界面。本项目也不包含独立的命令行转换程序，卡片由 Codex 按照 Skill 指令生成。

## 安装方法

### 前置条件

需要一个支持 Skills 的 Codex 环境。本 Skill 不需要安装 Python 包或其他运行时依赖。

### Windows PowerShell

在项目根目录执行：

```powershell
New-Item -ItemType Directory -Force "$HOME\.codex\skills" | Out-Null
Copy-Item -Recurse ".\skills\make-knowledge-cards" "$HOME\.codex\skills\"
```

如果设置了 `CODEX_HOME`，请将目标目录改为 `$env:CODEX_HOME\skills`。

### macOS 或 Linux

在项目根目录执行：

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R skills/make-knowledge-cards "${CODEX_HOME:-$HOME/.codex}/skills/"
```

安装后的核心文件结构如下：

```text
make-knowledge-cards/
├── SKILL.md
└── agents/
    └── openai.yaml
```

## 使用方法

### 转换粘贴的文章

在 Codex 对话中调用 Skill，并粘贴原文：

```text
使用 $make-knowledge-cards，把下面的文章整理成知识卡片：

<在这里粘贴文章>
```

### 转换本地文件

提供当前工作区内的 Markdown 或 TXT 文件路径：

```text
使用 $make-knowledge-cards，把 notes/article.md 转换成知识卡片。
```

如果同时提供粘贴文本和多个文件，Skill 默认将用户明确指定的内容作为一个整体处理；也可以要求分别生成卡片。

## 输入输出示例

输入：

```text
使用 $make-knowledge-cards 处理下面的文章：

间隔效应指把复习分散在不同时间进行，这通常比把学习集中在一次完成更有利于长期保持。每次复习之间留出间隔，会让记忆提取变得稍有难度，而这种提取练习能够强化记忆。

睡眠可以帮助刚形成的记忆逐渐稳定，使人之后更容易提取它们。不过，睡眠不能代替认真理解和练习。
```

输出：

```markdown
## 卡片 1：间隔复习有利于长期保持

- **核心知识：** 将复习分散在不同时间，通常比集中学习更有利于长期保持。
- **简明解释：** 复习间隔会让记忆提取稍有难度，而这种提取练习能够强化记忆。
- **自测问题：** 与集中学习相比，间隔复习主要改善哪一种学习结果？

## 卡片 2：睡眠帮助记忆稳定

- **核心知识：** 睡眠可以帮助刚形成的记忆逐渐稳定，使其之后更容易被提取。
- **简明解释：** 睡眠支持新记忆的稳定和后续提取。
- **自测问题：** 睡眠会怎样影响刚形成的记忆？

## 卡片 3：睡眠不能替代学习

- **核心知识：** 睡眠不能代替对知识的认真理解和练习。
- **简明解释：** 睡眠能够帮助记忆稳定，但不能替代理解和练习。
- **自测问题：** 为什么不能只依靠睡眠来掌握知识？

注：原文仅支持以上 3 个独立且重要的知识点，因此未强行补足 5 张。
```

Skill 的完整行为规则见 [`skills/make-knowledge-cards/SKILL.md`](skills/make-knowledge-cards/SKILL.md)。
