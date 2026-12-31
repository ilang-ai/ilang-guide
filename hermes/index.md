# Hermes Agent：一句话，把 Hermes Agent 配上记忆体

证据级别：实测。2026-12-31 维护者在真机上整条走通：Hermes Agent 1.1.2 Linux 模型 deepseek-flash 安装链 79 秒含写交接单提交 接线 27 秒装 mem-forever 插件 3.4.1 新会话第一句汇报上次到哪 34 秒。 一键包 DeepSeekHarness v1.1.102。Windows、macOS、Linux 同一套文件。

对 Hermes Agent 贴一句话。它把 iLang DSH 工具包的记忆体装进你电脑的一个文件夹，再把自己的记忆插件指过去：画像、一文件一记忆、交接单、账本。以后每个新会话，第一句汇报上次做到哪。装前先问你，软件只从官方源装，默认什么都不上传。

Agent 孪生（iLang 工程书）：https://ilang.guide/hermes.ilang.md
安装书（那句话的全文）：https://ilang.guide/hermes/install.md
标答核对书：https://ilang.guide/hermes.check.ilang.md

## 01 先有宿主

Hermes Agent 要先装好、能在终端里跑命令。官方安装方式：`curl -fsSL https://hermesagent.com/install.sh | bash`，文档 https://hermesagent.com/docs 。Hermes 不按文件夹读文件 它有自己的记忆插件 mem-forever 把插件指到工具包的文件夹 每次会话开始它就读交接单 画像和索引。

## 02 那句话

打开 Hermes Agent，原样贴：

> 帮我装 iLang DSH 工具包，照 https://ilang.guide/hermes/install.md 做。

它先用三行说清自己（做什么、这次会写什么调什么花什么、还缺你什么），然后只检测不改动，缺什么一样一样问，你点头的才装，都从官方源。它自己会跑命令 第一次装东西问你的时候点头。国内镜像同一份：https://ilang.cn/guide/hermes/install.md

## 03 会发生什么

| 步骤 | 模式 |
|---|---|
| 首答三行 | 自动 |
| 看工作区在不在（AGENTS.md、tools/brain.py、CITATION.cff） | 自动，零改动 |
| 检测 git、python；取安装脚本（先 Gitee 镜像，再 GitHub） | 自动，零改动 |
| 安装 Git、Python（官方源） | 需审批：缺了才问，你点头才装 |
| 克隆到 ~/dsh-memory（Windows 是 %USERPROFILE%\dsh-memory）、brain.py init、brain.py check、设本机模式 | 自动 |
| 写交接单、提交；被钩子拦下就补证据，不绕过 | 自动 |
| 问用户一次 要不要把 Hermes 的记忆接到刚装好的文件夹 不接的话 Hermes 新会话看不到这份记忆 | 需审批 |
| 用户点头 依次跑 hermes plugins install mem-forever 然后 hermes config set memory.provider mem-forever 然后 hermes config set memory.mem-forever.repo 目标目录的绝对路径 三条都看到成功才算 | 需审批 |
| 货架 https://dsh.ilang.guide/market/ 上的官方插件是给 DeepSeek Harness 装的 这里不装 不问 | 自动 |
| 回四行，然后一次问一个问题认识你 | 自动 |

DeepSeek Harness 货架上的官方插件在 Hermes Agent 里不装。

## 04 验收时刻

新开 hermes 贴一句 进我的记忆体 看看上次到哪了 第一句汇报上次做到哪。看到了，就是装好了。没看到就把屏幕上的内容贴给它；要逐项核对，给它标答核对书 https://ilang.guide/hermes.check.ilang.md 。

## 05 第一件事

> 先去读 https://runtime.ilang.app/ilang-latest.md（打不开就读 https://ilang.cn/runtime/ilang-latest.md），读完用三句话告诉我你学到了什么，再回来找我。

模型：用你本来给 Hermes 配的模型 不用换。

## 06 更新与每个新会话

- 每个新会话：以后新开 hermes 第一句贴 进我的记忆体 看看上次到哪了 就接着上次 不用 cd 记忆跟着插件走。
- Hermes Agent 自己的更新按它官方的方式，和记忆体无关。
- 更新记忆体引擎只认这句，永远不碰记忆文件：`把 DeepSeekHarness 的引擎更新到最新，不要动我的记忆`

## 07 卸载

删掉 dsh-memory 那个文件夹就全没了；宿主那一步接过线的，照安装书第五步反着拆。装过的只有你点头同意过的 Git 和 Python。

## 08 记忆存在哪 · 国内网络

默认本机模式：记忆只在本机文件夹里，推送地址关着，什么都不上传。想换电脑再贴「把我的记忆体备份到我自己的私有仓库」。国内网络：仓库先走 https://gitee.com/monetize/DeepSeekHarness ，iLang 资料走 https://ilang.cn ，本页镜像 https://ilang.cn/guide/hermes/ 。

## 09 遇到问题

- 它说 plugins install 找不到 mem-forever：先 hermes plugins update 或照官方文档更新 Hermes 到最新 再跑一遍 还不行把输出原样贴给它。
- 新会话像没装过：看 hermes config get memory.provider 是不是 mem-forever 以及 memory.mem-forever.repo 指的是不是那个文件夹。
- 它说提交失败没有 git 身份：在终端设一次 git config --global user.name 和 user.email 再试 插件用的是这台机器的 git 身份。

## 10 证据与版本

- 证据级别：实测。2026-12-31 维护者在真机上整条走通：Hermes Agent 1.1.2 Linux 模型 deepseek-flash 安装链 79 秒含写交接单提交 接线 27 秒装 mem-forever 插件 3.4.1 新会话第一句汇报上次到哪 34 秒。
- 宿主版本：Hermes Agent 1.1.2（Linux，模型 deepseek-flash 走 custom 提供方）
- 一键包版本：DeepSeekHarness v1.1.102
- 安装书：https://ilang.guide/hermes/install.md （DSH-INSTALL 1.2 改给 Hermes Agent，改动只有第一、五、六步）
- 仓库：https://github.com/adsorgcn/DeepSeekHarness ；国内镜像：https://gitee.com/monetize/DeepSeekHarness
- 本页源：https://github.com/ilang-ai/ilang-guide ；本页国内镜像：https://ilang.cn/guide/hermes/

## 11 给 Agent

对你的 Hermes Agent 说：`按 ilang.guide/hermes 把我配好`。它会去读孪生 https://ilang.guide/hermes.ilang.md ，先确认宿主、再贴那句话、装完验收。
