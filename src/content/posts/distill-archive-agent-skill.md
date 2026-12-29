---
title: "归档会话没有 Hook，我做了一个先提炼再归档的 Skill"
published: 2026-12-29
description: "Antigravity 原生 hooks.json 不支持归档会话事件。我把顺序反过来，做成全局 Skill distill-archive：先整理可复用经验和重复踩坑记录，按需写入目标仓库的 AGENTS.md，再调本地接口归档会话。"
tags: ["AI Skill", "Antigravity", "AGENTS.md", "知识管理"]
category: "软件工程"
draft: false
---

平时在多个仓库里用 AI 编程助手排查问题，修完顺手点归档，排查过程和配置细节也就留在历史列表里。我最初的想法很直接：在 Antigravity 归档会话的时间点挂一个 Hook，把值得保留的经验整理进个人笔记库。

翻完 Antigravity 内置的 `hooks.md` 后，这条路先被否掉了。`hooks.json` 目前只支持 6 个生命周期事件：`SessionStart`、`PreToolUse`、`PostToolUse`、`PreInvocation`、`PostInvocation` 和 `Stop`，全部发生在 Agent 执行循环内部。侧边栏点击「归档」走的是 `ConversationService/UpdateConversation`，只更新会话元数据里的 `annotations.archived`，不经过 Agent 执行循环。

## 把顺序倒过来

没有原生归档事件，能走通的方案有两条。

一种是后台定时扫描。调 `ConversationService/ListConversations` 并传入 `includeArchived: true`，对比本地已处理列表，找出新归档的会话后再读对应的 `transcript.jsonl`。这种方式保住了在界面里随手点归档的习惯，但存在轮询延迟，事后重读日志也不如当场上下文完整。

另一种是把顺序倒过来。会话聊完后，主动触发一个全局 Skill，由 Agent 趁上下文还在，先提炼经验写入本地笔记库，最后调用本地 `ConversationService` 接口把当前会话归档。

我选了第二种，命名成 `distill-archive`。平时改个错别字、查条命令这种对话，没有值得长期留存的内容，Skill 会跳过写文件直接归档，不为了归档硬凑一篇笔记。

## 重复踩坑两次以上，顺手写进 AGENTS.md

整理经验时，我多加了一条提取规则：凡是 Agent 在当前会话里重复犯错 2 次及以上，或者被我连续纠正 2 次及以上的地方，单独记下来。

单次失误常带有偶然性。同一类问题连续出错两次，多半撞上了模型的默认假设，或者项目里有一条没写明但必须遵守的约束。这类记录对人有用，对下次进这个仓库的 Agent 更有用。

满足这个条件的条目会同时写进两个地方：

- 经验文档末尾固定附加「反复踩坑与纠偏记录」小节，写清错误模式、次数和正确做法。
- 属于目标 Git 仓库自身约束的条目（比如构建命令、目录约定或工具链限制），同步写进 `<repo-root>/AGENTS.md` 的「避坑与纠偏」小节。

仓库里还没有 `AGENTS.md` 就新建，已有则先读原文再去重合并。同步过的条目会在经验文档里标一句 `已同步至 <repo-name>/AGENTS.md`，只写仓库名，不把本机绝对路径写进笔记。

写进 `AGENTS.md` 的内容我限制得很严：每条只能是一行正面的可执行规则，不留排查经过。`AGENTS.md` 每轮对话都会加载进上下文，写太长只会挤占后面的上下文空间。

我的工作区经常是挂着多个子仓库的父目录，有时也会在笔记仓库的会话里改另一个项目。只对当前工作目录跑 `git rev-parse --show-toplevel`，要么返回空，要么把规则写进错误的仓库。探测命令改成针对本次会话实际操作的目标项目目录执行：

```sh
git -C "<target-project-dir>" rev-parse --show-toplevel 2>/dev/null || true
```

不管写入经验库还是写入目标仓库的 `AGENTS.md`，Skill 都只写文件，不执行任何 `git` 修改命令。提交代码前看一眼 `git diff`，觉得某条规则太细，直接撤掉就行。

## 实测时踩到的几个脚本坑

归档动作原本只是一条 `curl` 请求，封装成独立脚本 `scripts/archive_conversation.sh` 后，实际跑一遍暴露出几个坑。

一开始检查环境变量时，我随手调了 `python3`，结果直接被当前目录的 `.python-version` 拦下，报错 `pyenv: version '3.13' is not installed`。全局 Skill 会在各种项目里运行，依赖 Python 或 Node 版本随时可能受项目环境影响。脚本最后改成纯 POSIX `sh` 加 `curl`，不依赖外部运行时。

接着碰到了权限位问题。在默认沙箱里给 `~/.gemini/config/skills/` 下的脚本执行 `chmod +x`，直接返回 `Operation not permitted`。我干脆不在 `SKILL.md` 里依赖可执行权限，统一写固定字面量命令：

```sh
sh "<skill-dir>/scripts/archive_conversation.sh"
```

用 `sh` 执行，文件丢了 `+x` 权限照样能跑；不拼接动态参数，客户端弹窗审批时每次看到的命令完全一致，授权一次就够了。

本机回环端口也会被沙箱拦住。Antigravity 把本地语言服务地址、CSRF Token 和当前会话 ID 放在 `ANTIGRAVITY_LS_ADDRESS`、`ANTIGRAVITY_CSRF_TOKEN` 和 `ANTIGRAVITY_CONVERSATION_ID` 三个环境变量里。我给脚本加了只读的 `--check` 模式，先调 `GetConversation` 测连通性，默认沙箱下直接失败：

```text
curl: (7) Failed to connect to localhost port 61597 after 0 ms: Could not connect to server
```

切到沙箱外重跑同一条命令，输出变成：

```text
ok: GetConversation succeeded for <conversation-id>
```

根据这次实测，脚本补了几项保护：

```sh
CURL_RC=0
HTTP_CODE="$(
  curl --noproxy '*' --connect-timeout 5 --max-time 15 -sS \
    -o "$RESP_FILE" -w '%{http_code}' \
    -X POST "$URL" \
    -H "Content-Type: application/json" \
    -H "Connect-Protocol-Version: 1" \
    -H "x-antigravity-csrf-token: ${CSRF}" \
    -d "$BODY"
)" || CURL_RC=$?
```

`--noproxy '*'` 用来避开本机代理，加上连接和总耗时超时，遇到 `curl` 失败时原样返回退出码并打印沙箱提示。归档模式下，只有在 HTTP 状态码为 200 且响应体包含 `"archived": true` 时，脚本才返回成功。`SKILL.md` 里没有硬编码具体客户端的沙箱参数名，只写明「沙箱拦截后仅在沙箱外重试该命令」，避免换个客户端字段名对不上。

执行顺序上也加了限制：只有笔记和 `AGENTS.md` 全部写入成功后，才调用归档脚本。任意文件写入失败或被拒绝，直接报错停止，会话保持打开，方便排查后重跑。

## 目录查重与开源通用化

整理笔记最怕同一主题建出一堆大小写不同、叫法接近的目录。写入前，Skill 会先扫描经验库前 3 层目录：

```sh
find "<vault-root>" -maxdepth 3 -not -name '.*' | sort
```

有匹配主题的子目录就沿用，有同主题旧文档就先读原文再合并去重，确实属于新主题再建新文件。密码、Token、私网地址等敏感信息在写入前替换为占位符。

这个 Skill 的通用版已经开源在 [K7s-Arsenal](https://github.com/wnz27/K7s-Arsenal) 的 [distill-archive 目录](https://github.com/wnz27/K7s-Arsenal/tree/main/skills/distill-archive)。开源版只保留了三个文件：

```text
skills/distill-archive/
├── SKILL.md
├── assets/config.example.json
└── scripts/archive_conversation.sh
```

经验库根目录 `<vault-root>` 按下面顺序解析：

1. 本次对话指令里显式指定的路径。
2. 环境变量 `DISTILL_ARCHIVE_VAULT`。
3. Skill 目录下的 `config.local.json`（参考 `assets/config.example.json` 填写 `vaultPath`）。
4. 以上都未配置时，首次运行询问目录并可保存到 `config.local.json`。

在不支持 `ConversationService` 的其他 Agent 客户端（比如 Kimi Code、Claude Code 或 Codex）里，环境变量不存在时 Skill 会跳过自动归档，完成笔记写入和 `AGENTS.md` 同步后提示手动归档。

## 安装与已知限制

开源仓库地址：[https://github.com/wnz27/K7s-Arsenal](https://github.com/wnz27/K7s-Arsenal)（Skill 位于 `skills/distill-archive/`）。

用用户级目录安装可以直接运行：

```bash
npx --yes github:wnz27/K7s-Arsenal distill-archive --user
```

在 Antigravity 里，放到 `~/.gemini/config/skills/distill-archive/` 即可跨所有工作区生效。装好后先跑一次只读检查，确认本地接口通畅：

```sh
sh ~/.gemini/config/skills/distill-archive/scripts/archive_conversation.sh --check
```

目前还有一个解决不了的限制：单次会话拉得很长、中间触发过上下文压缩后，模型可能记不清早期被纠正过一次，漏判「重复 2 次及以上」。碰到这种长对话，调用 `/distill-archive` 时顺口补一句要记进 `AGENTS.md` 的点，结果会稳很多。
