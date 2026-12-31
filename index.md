# ilang.guide：一句话，配好你的 Agent

iLang 官方指导站：怎么在你的 Agent 上用 iLang。一个宿主一页。人看页面，Agent 取 `.ilang.md` 孪生照做。

## 第一个宿主：DeepSeek Harness（DSH）

贴一句话，DSH 自己装齐记忆体、新手教程、一键安装、技能库。装环境先问你，软件只从官方源装，默认本机模式什么都不上传。

- 人看的页面：https://ilang.guide/dsh/
- Agent 取的孪生：https://ilang.guide/dsh.ilang.md
- 对 DSH 说一句：`按 ilang.guide/dsh 把我配好`

验收时刻：关掉窗口，重开一个，把那个文件夹选为工作区，贴一句「进我的记忆体目录，看看上次到哪了。」；它的第一句应该汇报上次做到哪。看到了，就是装好了。

## 宿主

| 宿主 | 证据级别 | 页面 |
|---|---|---|
| DeepSeek Harness | 实测 2026-12-04（DSH 0.2.2-rc.5 ＋ 一键包 v1.1.68，本机整条走通） | https://ilang.guide/dsh/ |
| WorkBuddy | Linux 实测 2026-12-16（WorkBuddy 5.11.8 ＋ 专家 ilang-dsh v2.3.94 ＋ 一键包 v1.1.95），Windows 与 macOS 标答 | https://ilang.guide/workbuddy/ |
| Claude Code | Linux 实测 2026-12-31（Claude Code 2.1.327 Linux 模型 claude-sonnet-5-5 安装链 84 秒 提交前它问一次 点头后写交接单并提交 新窗口第一句汇报上次做到哪，一键包 v1.1.102，真机整条走通），Windows 与 macOS 标答 | https://ilang.guide/claude-code/ |
| Codex | Linux 实测 2026-12-31（Codex CLI 0.180.0 Linux 模型 gpt-6.3-astra 安装链 59 秒含写交接单提交 新会话第一句汇报已完成 下一步 待核实 23 秒，一键包 v1.1.102，真机整条走通），Windows 与 macOS 标答 | https://ilang.guide/codex/ |
| Hermes Agent | Linux 实测 2026-12-31（Hermes Agent 1.1.2 Linux 模型 deepseek-flash 安装链 79 秒含写交接单提交 接线 27 秒装 mem-forever 插件 3.4.1 新会话第一句汇报上次到哪 34 秒，一键包 v1.1.102，真机整条走通），Windows 与 macOS 标答 | https://ilang.guide/hermes/ |
| Gemini CLI | Linux 实测 2026-12-31（Gemini CLI 0.74.1 Linux 模型 gemini-3.8-flash 安装链约 100 秒含写交接单提交 末尾撞了每分钟 token 配额没回四行 新会话第一句汇报上次 63 秒 无人值守要信任目录并放行命令 交互用的人点允许就行，一键包 v1.1.102，真机整条走通），Windows 与 macOS 标答 | https://ilang.guide/gemini-cli/ |
| Grok Bot | 待实测 | — |

证据级别四档：实测（维护者真机走通并记日期）、标答（我们给标答和验收尺，用户端的 AI 对照自验自修，不同处即用户回报）、用户回报（真实用户走通）、待实测（没人走通，不写「已适配」）。

## 相关

- iLang 官网：https://ilang.ai ，中文：https://ilang.cn
- 本站源码：https://github.com/ilang-ai/ilang-guide
- 本站国内镜像（备案域名，微信、QQ 里分享用它）：https://ilang.cn/guide/
- DeepSeek Harness 一键包：https://github.com/adsorgcn/DeepSeekHarness （国内镜像 https://gitee.com/monetize/DeepSeekHarness ）
