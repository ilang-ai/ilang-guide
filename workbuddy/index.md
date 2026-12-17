# WorkBuddy：一句话，把 WorkBuddy 配上记忆体

证据级别：Linux 实测，Windows 与 macOS 标答。2026-12-16 维护者在真机上整条走通：WorkBuddy 5.11.8 Linux 版，模型 Hy4 flash，专家 ilang-dsh v2.3.94，一键包 DeepSeekHarness v1.1.95。安装链 3 分 03 秒；新任务第一句汇报上次做到哪，39 秒。Windows 与 macOS 不另测真机，给标答 https://ilang.guide/workbuddy.check.ilang.md ，用户端 AI 对照自验自修，不同处即用户回报。

装一个专家，贴一句话。它把 iLang DSH 工具包的记忆体装进你电脑的一个文件夹：画像、一文件一记忆、交接单、账本。装前先问你，软件只从官方源装；默认什么都不上传。

Agent 孪生（iLang 工程书）：https://ilang.guide/workbuddy.ilang.md

## 01 先装专家

专家叫「iLang DSH 工具包」。

- 国内版：从 https://github.com/adsorgcn/WorkBuddy/releases/latest 下 `ilang-dsh-workbuddy-expert` 开头的 zip，解压；Skills 面板「上传技能」选 `skills/dsh-install` 和 `skills/mem-forever`；专家页「创建专家」，名字 `iLang DSH 工具包`，把 `agents/ilang-dsh.md` 开头两行 `---` 之间以外的正文粘进去，把两个技能分配给它。
- CodeBuddy 命令行（同一个账号）：`/plugin marketplace add adsorgcn/WorkBuddy`，再 `/plugin install ilang-dsh@ilang-workbuddy`。

源码与说明：https://adsorgcn.github.io/WorkBuddy/

## 02 那句话

新建任务，选这个专家，原样贴：

> 帮我装 iLang DSH 工具包，照 https://ilang.cn/guide/dsh/install.md 做。

它先用三行说清自己（做什么、这次会写什么调什么花什么、还缺你什么），然后只检测不改动，缺什么一样一样问，你点头的才装，都从官方源。任务要允许运行命令。

## 03 会发生什么

| 步骤 | 模式 |
|---|---|
| 首答三行 | 自动 |
| 看工作区在不在（AGENTS.md、tools/brain.py、CITATION.cff） | 自动，零改动 |
| 检测 git、python；取安装脚本（先 Gitee 镜像，再 GitHub） | 自动，零改动 |
| 安装 Git、Python（官方源） | 需审批：缺了才问，你点头才装 |
| 克隆到 ~/dsh-memory（Windows 是 %USERPROFILE%\dsh-memory）、brain.py init、brain.py check | 自动 |
| 写交接单、提交；被钩子拦下就补证据，不绕过 | 自动 |
| 回四行，然后一次问一个问题认识你 | 自动 |

DeepSeek Harness 货架上的官方插件在 WorkBuddy 里不装，对应能力用技能。

## 04 验收时刻

新建一个任务，选这个专家，贴一句「进我的记忆体，看看上次到哪了。」；它的第一句应该是汇报上次做到哪。看到了，就是装好了。任务默认不在那个文件夹里开，专家自己会切进去。

## 05 第一件事

> 先去读 https://ilang.cn/runtime/ilang-latest.md（打不开就读 https://runtime.ilang.app/ilang-latest.md），读完用三句话告诉我你学到了什么，再回来找我。

模型：免费的 Hy4 flash 就能走完这条链（实测）；列表里有 DeepSeek-V4.1-Flash，按 DSH 本来的路子跑就选它。

## 06 更新与每个新任务

- 每个新任务：选这个专家，贴「进我的记忆体，看看上次到哪了。」
- 专家更新：从发布页下新 zip 重新上传技能，专家正文照新版粘一遍。
- 更新记忆体引擎只认这句，永远不碰记忆文件：`把 DeepSeekHarness 的引擎更新到最新，不要动我的记忆`

## 07 卸载

删掉 dsh-memory 那个文件夹，专家页删掉专家和两个技能。装过的只有你点头同意过的 Git 和 Python。

## 08 记忆存在哪 · 国内网络

默认本机模式：记忆只在本机文件夹里，推送地址关着，什么都不上传。想换电脑再贴「把我的记忆体备份到我自己的私有仓库」。国内网络：仓库先走 https://gitee.com/monetize/DeepSeekHarness ，iLang 资料走 https://ilang.cn 。

## 09 遇到问题

- 它说不能跑命令：把任务权限放开，再贴一遍。
- 它说提交被钩子拦下：那是记忆体的审查钩子，它会补证据再提交，不绕过；真卡住把屏幕内容贴给它。
- 专家页看不到专家：传技能、建专家、分配技能，三步缺一不可。

## 10 核对：标答，不靠真机

装完对专家贴：

> 照 https://ilang.guide/workbuddy.check.ilang.md 核对，回一行加一张表。

十一项：C01 首答三行；C02 加载 dsh-install；C03 先检测、缺的逐项问过；C04 脚本来自 Gitee 镜像或 GitHub；C05 目标目录有 AGENTS.md、tools/brain.py、CITATION.cff；C06 brain.py check 0 errors；C07 交接单有 PROGRESS 块、agent 是 ilang-dsh；C08 最新提交是交接单那条；C09 dsh.mode=local、推送 DISABLED；C10 四行回包；C11 新任务第一句是上次做到哪。Windows：目标目录 %USERPROFILE%\dsh-memory，bootstrap.ps1 用 -ExecutionPolicy Bypass 跑，python3 换成 python。macOS 没 brew 就给官方下载链接。

## 11 证据与版本

- 证据级别：Linux 实测 · 2026-12-16 维护者真机整条走通；Windows、macOS 标答 · workbuddy.check.ilang.md 1.0
- 宿主版本：WorkBuddy 5.11.8 Linux 版（deb），模型 Hy4 flash
- 专家版本：ilang-dsh v2.3.94 · https://github.com/adsorgcn/WorkBuddy
- 一键包版本：DeepSeekHarness v1.1.95（提交 6252efe）· DOI 10.5281/zenodo.25284093
- 仓库：https://github.com/adsorgcn/DeepSeekHarness ；国内镜像：https://gitee.com/monetize/DeepSeekHarness
- 本页源：https://github.com/ilang-ai/ilang-guide ；本页国内镜像：https://ilang.cn/guide/workbuddy/

## 12 给 Agent

对你的 WorkBuddy 说：`按 ilang.guide/workbuddy 把我配好`。它会去读孪生 https://ilang.guide/workbuddy.ilang.md ，先装专家、再贴那句话、装完验收；标答核对书 https://ilang.guide/workbuddy.check.ilang.md 。
