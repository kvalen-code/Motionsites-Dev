<div align="center">

<a href="https://motionsites.dev">
  <img src="https://motionsites.dev/logo-wordmark.png" alt="RYAI" width="360">
</a>

### 用大白话说清你要什么，拿到一份施工方案，然后用现成组件把它建出来。

**1600+ 生产级提示词与 React 组件，直接接进你的 AI 编程工具。**

[motionsites.dev](https://motionsites.dev) · [ryai.ai](https://ryai.ai) · [浏览素材库](https://motionsites.dev/prompts)

[English](README.md) · [简体中文](README.zh-CN.md)

</div>

---

## 任何 AI 编程工具都能用

**MCP 服务端**是标准的 [Model Context Protocol](https://modelcontextprotocol.io) 端点，
只要工具支持 MCP 就能接：

> Claude Code · Claude Desktop · ChatGPT · Cursor · VS Code（Copilot）· Windsurf · Cline · Zed · 以及其它任何 MCP 客户端

```
https://motionsites.dev/api/mcp
```

**引导与施工逻辑**提供两种格式，不落下任何工具：

| 你用的工具 | 怎么接 |
|---|---|
| Claude Code | 装插件，技能自动加载 |
| Codex · Cursor · Windsurf · Zed · Gemini CLI · Devin · Junie · Aider · goose · VS Code | 把 [`AGENTS.md`](AGENTS.md) 复制到项目根目录 |
| 其它 | 让你的 agent 读 [`AGENTS.md`](AGENTS.md)，它就是普通 Markdown |

### Claude Code

```
/plugin marketplace add kvalen-code/Motionsites-Dev
/plugin install ryai
```

### 其它工具

在设置里添加上面那个 MCP 地址，再把 [`AGENTS.md`](AGENTS.md) 放进项目根目录。
**搜索素材库不需要账号。**

---

## 为什么比让 AI 从零生成划算

### 成本大约低 6 倍

素材库里超过一半带**真实组件代码**。这些区块直接下载到磁盘，
**根本不进模型的上下文**——你付的是查询的输入 token，而不是生成的输出 token，
而输出 token 的单价大约是输入的 5 倍。

按一个 8 区块落地页实测：

| | 输入 | 输出 | 约合成本 |
|---|---|---|---|
| **用 RYAI** | 13K | 7.5K | **$0.15** |
| 从零生成（含约 2.5 轮返工） | 30K | 60K | **$0.99** |

单个组件平均约 1 万字符 TSX。通过 RYAI 取两个只花约 **1166 字符**上下文——
回来的只有下载地址，代码进磁盘。

### 不问你技术问题

最多五个问题，一句黑话都没有：

> 需要用户登录、保存数据吗？——**不是**「要不要后端」
> 想要什么感觉？——**不是**「新拟态还是野兽派」

技术栈、路由、文件结构都替你定了。你只回答这个网站**是干什么的**。

### 区块是真的，不是对区块的描述

方案里每个区块都是搜索素材库得到的真实条目，**绝不是模型编出来的 slug**。
57% 带可运行的 React + Tailwind 代码和依赖清单，其余带一份详细提示词供生成。

---

## 素材库里有什么

**1600+ 条**，在 [motionsites.dev](https://motionsites.dev) 可浏览：

| 类型 | 内容 |
|---|---|
| `sections` | 页面区块——首屏、定价、评价、FAQ、页脚、特性…… |
| `sites` | 完整单页站点 |
| `apps` | 仪表盘、移动应用界面、工具界面 |
| `backgrounds` | 循环背景视频与渐变 |
| `skill-mcp` | 精选的第三方 agent skill 与 MCP 服务导航 |

两个合集：**Motionsites**（700+）与 **Jiro**（1000+）。技术栈为 React、TypeScript、
Tailwind CSS、Framer Motion / Motion、GSAP、Lucide。

---

## 怎么用

### 1. 规划

先问，再规划。一句话的需求不会直接产出方案——技能会一次问一个问题：给谁看、访客要能做什么、已经确定要哪些页面，并且在搜索**之前**先把**风格方向**定下来（同一个 hero 有十几种视觉语言，事后挑等于搜两遍）。

最多五个问题，全是人话：

> 访客来这里要能做什么？——*而不是*「需要后端吗」
> 你希望它看起来什么感觉？——*而不是*「新拟物还是野兽派」

技术栈、路由与目录结构由技能决定，你只回答「网站做什么」和「看起来什么感觉」。

定完之后，「我想给我的咖啡店做个网站」会变成一份 `PROJECT.md`，每个区块都指向真实素材：

```markdown
# 咖啡店网站
技术栈：Next.js + Tailwind
## 首页
- [ ] hero      — coffee-shop-header-laounge   (code)
- [ ] features  — bento-grid-stats             (code)
- [ ] pricing   — nimbus-pricing               (prompt)
```

### 2. 施工

`(code)` 的区块下载到磁盘；`(prompt)` 的按提示词逐个生成。依赖取并集，一次装完。

---

## MCP 工具

| 工具 | 鉴权 | 返回 |
|---|---|---|
| `search_prompts` | 无需 | 匹配的区块：标题、描述、预览图、是否带代码、需要哪个会员档 |
| `get_prompt` | API Key + 永久通行证 | 单条提示词正文，用于没有现成代码的区块 |
| `fetch_blocks` | API Key + 永久通行证 | 每个文件一个签名下载地址 + 依赖清单——代码不进上下文 |
| `get_scaffold` | API Key + 永久通行证 | 完整脚手架模板的 git clone 地址 |

光有 API Key 不够：`get_prompt`、`fetch_blocks`、`get_scaffold` 每次调用都会校验会员身份。两档：

- **MCP 调用只认永久通行证。** `get_prompt`、`fetch_blocks`、`get_scaffold` 对任意年费档
  一律返回 `{"error":"membership_required","tier":"lifetime"}`；`search_prompts` 仍免费。
- **站内浏览器浏览**阶梯不变——年费可看普通区块——但 Skill / MCP 接入说明
  （`kind: "skill-mcp"`）同样只随永久档提供。

API Key 在 [motionsites.dev/dashboard/mcp-keys](https://motionsites.dev/dashboard/mcp-keys)
创建，以 `Authorization: Bearer sk-ryai-...` 发送。

## 当前状态

| 组成 | 状态 |
|---|---|
| `ryai-plan` / `ryai-build` 技能 | 已可用 |
| 面向其它工具的 `AGENTS.md` | 已可用 |
| `search_prompts` | **已上线**——免费，无需账号 |
| `get_prompt` / `fetch_blocks` / `get_scaffold` | **已上线**——需要 API Key + 永久通行证 |

全部已上线。搜索不需要账号；取正文、代码与脚手架需要 API Key **与永久通行证**，
两者都在 [motionsites.dev/dashboard/mcp-keys](https://motionsites.dev/dashboard/mcp-keys) 获取。

---

## 价格

浏览与搜索免费；取正文、组件代码与脚手架需要会员。当前档位（价格以站内为准）：

| 档位 | 覆盖范围 | 年费 | 永久 |
|---|---|---|---|
| Motionsites 提示词 | 站内提示词库 | ¥59 / $39 | ¥99 / $69 |
| 21st.dev + ReactBits | 品牌组件栏目 | ¥99 / $69 | ¥159 / $109 |
| Opus 视频 | Opus 视频栏目 | ¥99 / $49 | ¥139 / $89 |
| JiroMax + Motionsites | 双站点提示词 | ¥159 / $109 | ¥219 / $149 |
| 全站 | 所有栏目与来源 | ¥258 / $179 | ¥388 / $269 |

三条使用规则：

1. **站内浏览按档位**：年费可看对应内容，未覆盖的栏目会提示升级。
2. **MCP 取正文/代码/脚手架只认永久通行证**：任意永久档（主会员或栏目永久）均可；
   年费一律返回 `{"error":"membership_required","tier":"lifetime"}`，`search_prompts` 仍免费。
3. **Skill / MCP 接入说明在站内也只随永久档提供**：年费档（含全站年费）看不到。

详见 [motionsites.dev](https://motionsites.dev) 或 [ryai.ai](https://ryai.ai)。

## 链接

- **素材库与会员** — [motionsites.dev](https://motionsites.dev) · [ryai.ai](https://ryai.ai)
- **浏览提示词** — [motionsites.dev/prompts](https://motionsites.dev/prompts)
- **创建 API Key** — [motionsites.dev/dashboard/mcp-keys](https://motionsites.dev/dashboard/mcp-keys)

## 许可

MIT，见 [LICENSE](LICENSE)。插件本身开源；它连接的提示词与组件库是付费产品。
