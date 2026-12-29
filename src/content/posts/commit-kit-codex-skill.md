---
title: "我把 Git 提交规范的安装指南写成了一个 Codex Skill"
published: 2026-12-29
description: "把一份安装笔记做成 commit-kit 后，我用 37 条提交信息核对了新旧规则，又给 Git 钩子加了一行注释，试试第二次初始化会不会覆盖它。"
tags: ["Git", "Codex", "AI Skill", "Commitlint"]
category: "软件工程"
draft: false
---

我有一份《Git Commit 规范工具安装指南》。照着它给新项目配提交规范，得装几个 npm 包，再把几段 JSON 合并到 `package.json` 里。

我把笔记交给 Codex，请它做成一个 Skill，进到项目里敲一条命令就能配好。连 `commit-kit` 这个名字也是它取的。

第一版跑通后，我又追问了一句。

> 重复使用 `commit-kit init` 会替换更新吗？

我翻回笔记，发现初始化 Commitizen 适配器的命令末尾带着 `--force`。旁边还有一行注释，提醒我只在需要覆盖已有适配器时才加这个参数。手动安装时，我会停在这里看一眼仓库。做成 Skill 后，得把这个判断写进脚本。

## 第二次运行，别再追加一次 Husky

拿一个安装依赖时会自动构建的项目来说，`package.json` 里已经有了 `prepare` 脚本。要让 Husky 在构建后装好 Git 钩子，我希望看到这样的改动。

```diff
- "prepare": "npm run build"
+ "prepare": "npm run build && husky"
```

直接赋值会把构建命令删掉。如果每次都在末尾追加，第二次运行就会把脚本改成 `npm run build && husky && husky`，Husky 得跑两遍。

脚本会先检查 `prepare` 里写了什么。

```js
const scripts = pkg.scripts ??= {}
if (!scripts.prepare) scripts.prepare = 'husky'
else if (!/(^|&&\s*)husky\s*$/.test(scripts.prepare)) {
  if (/\bhusky\b|\bghooks\b/.test(scripts.prepare)) throw Error('已有自定义 prepare 钩子')
  scripts.prepare += ' && husky'
}
```

这段代码只认几种常见写法。碰到 `husky && npm run build`，虽然两条命令都在，顺序却和模板相反。脚本会停下来，保留原文。我不想让一条初始化命令替项目决定先装钩子还是先构建。

## 我把哪些事交给了 Codex

我在本机给同一个脚本留了两个入口。终端里运行 `commit-kit init`，在 Codex 会话里输入 `$commit-kit init`。终端命令是指向脚本的符号链接，装好 Skill 后还要单独建这个链接。

```text
commit-kit/
├── SKILL.md
├── agents/openai.yaml
├── scripts/commit-kit.cjs
└── assets/commitlint.config.cjs
```

我在 `SKILL.md` 的描述里特意写了一句。

> 用于 commit-kit init 或明确要求配置提交规范时，不用于日常提交或撰写提交信息。

「帮我给项目配一下提交规范」和「按项目规范帮我写条提交信息」只差几个字。前一句允许改项目配置，后一句只需要读现有规则。我还在正文里限定了脚本跑完后 Codex 能做的事，提醒我检查文件，把暂存和提交留给我。

实际改文件的是 `scripts/commit-kit.cjs`。它先找 Git 仓库根目录，所以从子目录运行，改的也是根目录的配置。目前只支持主工作树里的 npm 项目。遇到 pnpm、Yarn 或 Bun 的锁文件就退出，避免给仓库多添一份 npm 锁文件。

校验规则放在 `assets/commitlint.config.cjs` 里。初始化时，脚本把它复制到项目根目录，项目往后就用自己的这份配置。

## 旧配置里的 100 个字符怎么算

第一版照着笔记装了 ghooks 和 validate-commit-msg。安装时 npm 提示校验包已经弃用，我决定换成 Husky 和 Commitlint，保留原来的提交习惯。

平时我用 `npx cz` 调起 Commitizen，按提示选类型、填范围和描述。有人习惯直接敲 `git commit -m`，所以校验放在两种写法都会经过的 Git 钩子里。`.husky/commit-msg` 只有一行。

```sh
commitlint --edit "$1"
```

Git 把存放提交信息的文件名传给钩子。Commitlint 读取这份文件，按仓库里的规则检查。迁移时，我差点被旧配置里的一个名字误导。

```json
{ "maxSubjectLength": 100 }
```

光看名字，我会把它译成「描述最多 100 个字符」。翻到旧校验器的源码，拿来比较长度的变量叫 `firstLine`，连类型、括号、冒号和空格都算在内。

算上冒号后的空格，`fix(redis):` 占了 12 个字符，描述还能写 88 个。去掉范围，`fix:` 只占 5 个字符，描述就能多写 7 个字符。

我用同一批提交信息测试新旧校验器，其中两条只差一个字母。

```js
'fix: ' + 'a'.repeat(95)  // 整行 100 个字符，通过
'fix: ' + 'a'.repeat(96)  // 整行 101 个字符，拒绝
```

再看 `fix(redis): Test API.`，旧版允许描述以大写字母开头，也允许句号结尾。引入 `@commitlint/config-conventional` 后，我显式关掉了这两项检查。带 `fixup!` 或 `squash!` 前缀的提交仍要检查格式，标题长度不限。

最后测了 37 条，覆盖原来的 11 种类型、可选范围、长度边界和几种特殊提交。两边对这批样本的判断一致。

沿用旧版默认配置的仓库可以直接迁移。脚本会移除旧配置和对应的开发依赖，启用新钩子。碰到额外的 `pre-push` 命令，迁移就会暂停。直接删掉整段 ghooks 配置，项目在推送前做的检查也会跟着消失。

## 一条只在我电脑上生效的忽略规则

最后补的一项检查和提交信息无关。在一个原来没用过 npm 的项目里装完工具，`git status` 里可能会多出整个 `node_modules/`。我想让脚本顺手补上忽略规则。

最初想到的办法是看 Git 有没有忽略这个目录。我在临时仓库里做了个实验，把 `node_modules/` 写进只在本地生效的 `.git/info/exclude`，再查匹配结果。

```console
$ git check-ignore -v --no-index node_modules/
.git/info/exclude:7:node_modules/    node_modules/
```

我这边的工作区看起来很干净。换台机器重新克隆，刚加的这条规则就没了。

于是脚本还要看输出左边的文件名。如果规则只来自本机，脚本就往仓库根目录的 `.gitignore` 追加一行。再跑同一条命令，结果变了。

```console
$ git check-ignore -v --no-index node_modules/
.gitignore:1:node_modules/    node_modules/
```

仓库里已经写了 `/node_modules` 或 `**/node_modules/`，只要匹配生效，脚本就跳过。对于 Git 已经跟踪的依赖文件，脚本只提醒，不动暂存区。

`.husky/` 里恰好有个容易弄反的例子。Husky 9 在 `.husky/_/` 下生成运行所需的文件，也在里面写好了忽略规则。项目自己的 `.husky/commit-msg` 要跟着代码提交。把整个目录忽略掉，同事装好了 Husky，也拿不到调用 Commitlint 的那一行。

## 留一行注释再试一次

我在临时仓库里暂存了配置文件。第二次运行 `commit-kit init` 后再查改动，`git diff` 没有输出。接着我在 `.husky/commit-msg` 末尾加了一行注释。

```diff
 commitlint --edit "$1"
+# keep this
```

再跑一次，终端里只剩这条提示。

```console
$ commit-kit init
commit-kit: 已有自定义配置：.husky/commit-msg
```

注释还在。脚本会补回缺失的文件，但对已有的 `.husky/commit-msg` 和 `commitlint.config.cjs`，它逐字比较内容。哪怕只多了一个换行，也要由维护者决定怎么合并。

最后，我把提交过配置的仓库克隆到另一个目录，模拟同事第一次拉代码。在新目录里我跳过了 `commit-kit init`，直接跑 `npm ci`，然后试着提交一条只写了 `bad` 的消息。

```text
✖   subject may not be empty [subject-empty]
✖   type may not be empty [type-empty]
```

这次看到报错，我才放心把安装指南收起来。同事拿到仓库就能用这套规则，不用再装我的 Skill。
