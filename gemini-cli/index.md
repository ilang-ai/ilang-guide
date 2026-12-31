# Gemini CLI：一句话，把 Gemini CLI 配上记忆体

证据级别：实测。2026-12-31 维护者在真机上整条走通：Gemini CLI 0.74.1 Linux 模型 gemini-3.8-flash 安装链约 100 秒含写交接单提交 末尾撞了每分钟 token 配额没回四行 新会话第一句汇报上次 63 秒 无人值守要信任目录并放行命令 交互用的人点允许就行。 一键包 DeepSeekHarness v1.1.102。Windows、macOS、Linux 同一套文件。

在终端里对 Gemini CLI 贴一句话。它把 iLang DSH 工具包的记忆体装进你电脑的一个文件夹：画像、一文件一记忆、交接单、账本。以后 cd 进那个文件夹运行 gemini，它自动读到 GEMINI.md，第一句汇报上次做到哪。装前先问你，软件只从官方源装，默认什么都不上传。

Agent 孪生（iLang 工程书）：https://ilang.guide/gemini-cli.ilang.md
安装书（那句话的全文）：https://ilang.guide/gemini-cli/install.md
标答核对书：https://ilang.guide/gemini-cli.check.ilang.md

## 01 先有宿主

Gemini CLI 要先装好、能在终端里跑命令。官方安装方式：`npm install -g @google/gemini-cli`，文档 https://geminicli.com/docs 。Gemini CLI 在哪个文件夹里启动 就自动读那个文件夹里的 GEMINI.md 工具包自带这个文件。

## 02 那句话

打开 Gemini CLI，原样贴：

> 帮我装 iLang DSH 工具包，照 https://ilang.guide/gemini-cli/install.md 做。

它先用三行说清自己（做什么、这次会写什么调什么花什么、还缺你什么），然后只检测不改动，缺什么一样一样问，你点头的才装，都从官方源。它每次要跑命令或写文件会问你 点允许就行 或启动时加 --approval-mode auto_edit。国内镜像同一份：https://ilang.cn/guide/gemini-cli/install.md

## 03 会发生什么

| 步骤 | 模式 |
|---|---|
| 首答三行 | 自动 |
| 看工作区在不在（AGENTS.md、tools/brain.py、CITATION.cff） | 自动，零改动 |
| 检测 git、python；取安装脚本（先 Gitee 镜像，再 GitHub） | 自动，零改动 |
| 安装 Git、Python（官方源） | 需审批：缺了才问，你点头才装 |
| 克隆到 ~/dsh-memory（Windows 是 %USERPROFILE%\dsh-memory）、brain.py init、brain.py check、设本机模式 | 自动 |
| 写交接单、提交；被钩子拦下就补证据，不绕过 | 自动 |
| 告诉用户一句 Gemini CLI 读的是文件夹里的 GEMINI.md 工具包自带 不用装扩展 工具包里那个 gemini-extension.json 是给别的用法的 这里不用 不要把整个工具包装成扩展 | 自动 |
| 货架 https://dsh.ilang.guide/market/ 上的官方插件是给 DeepSeek Harness 装的 这里不装 不问 | 自动 |
| 回四行，然后一次问一个问题认识你 | 自动 |

DeepSeek Harness 货架上的官方插件在 Gemini CLI 里不装。

## 04 验收时刻

在 dsh-memory 里重新运行 gemini 贴一句 进我的记忆体 看看上次到哪了 第一句汇报上次做到哪。看到了，就是装好了。没看到就把屏幕上的内容贴给它；要逐项核对，给它标答核对书 https://ilang.guide/gemini-cli.check.ilang.md 。

## 05 第一件事

> 先去读 https://runtime.ilang.app/ilang-latest.md（打不开就读 https://ilang.cn/runtime/ilang-latest.md），读完用三句话告诉我你学到了什么，再回来找我。

模型：用你本来登录的 Google 账号或 API 密钥 免费档就够。

## 06 更新与每个新会话

- 每个新会话：以后在终端 cd 进 dsh-memory 运行 gemini 第一句贴 进我的记忆体 看看上次到哪了 就接着上次。
- Gemini CLI 自己的更新按它官方的方式，和记忆体无关。
- 更新记忆体引擎只认这句，永远不碰记忆文件：`把 DeepSeekHarness 的引擎更新到最新，不要动我的记忆`

## 07 卸载

删掉 dsh-memory 那个文件夹就全没了；宿主那一步接过线的，照安装书第五步反着拆。装过的只有你点头同意过的 Git 和 Python。

## 08 记忆存在哪 · 国内网络

默认本机模式：记忆只在本机文件夹里，推送地址关着，什么都不上传。想换电脑再贴「把我的记忆体备份到我自己的私有仓库」。国内网络：仓库先走 https://gitee.com/monetize/DeepSeekHarness ，iLang 资料走 https://ilang.cn ，本页镜像 https://ilang.cn/guide/gemini-cli/ 。

## 09 遇到问题

- 它问要不要信任这个文件夹：选信任 Gemini CLI 不信任的目录里不跑命令 无人值守的机器设环境变量 GEMINI_CLI_TRUST_WORKSPACE=true。
- 无人值守跑它一直说命令被策略拒绝：它的策略引擎在没有人的时候把要确认的命令当拒绝 在 ~/.gemini/policies/ 下放一个 .toml 放行 run_shell_command 并允许重定向与命令替换 有人在的时候不用管 点允许就行。
- 目标目录要在它的工作区里：它只在启动目录和子目录里动文件 在家目录启动 dsh-memory 就在里面 别在别的目录启动再指到外面。
- 它每一步都问要不要允许：正常 点允许 或者启动时加 --approval-mode auto_edit 跑命令还是会问 这是它的规矩。
- 新开的 gemini 像没装过：多半不在那个文件夹里 先 cd 进 dsh-memory 再运行 gemini 它读的是当前文件夹的 GEMINI.md 底栏会显示读到了几个 context 文件。
- 它说提交被钩子拦下：那是记忆体自带的审查钩子在工作 它会按规则补上证据再提交 不绕过 真卡住把屏幕上的内容原样贴给它。

## 10 证据与版本

- 证据级别：实测。2026-12-31 维护者在真机上整条走通：Gemini CLI 0.74.1 Linux 模型 gemini-3.8-flash 安装链约 100 秒含写交接单提交 末尾撞了每分钟 token 配额没回四行 新会话第一句汇报上次 63 秒 无人值守要信任目录并放行命令 交互用的人点允许就行。
- 宿主版本：Gemini CLI 0.74.1（Linux，模型 gemini-3.8-flash）
- 一键包版本：DeepSeekHarness v1.1.102
- 安装书：https://ilang.guide/gemini-cli/install.md （DSH-INSTALL 1.2 改给 Gemini CLI，改动只有第一、五、六步）
- 仓库：https://github.com/adsorgcn/DeepSeekHarness ；国内镜像：https://gitee.com/monetize/DeepSeekHarness
- 本页源：https://github.com/ilang-ai/ilang-guide ；本页国内镜像：https://ilang.cn/guide/gemini-cli/

## 11 给 Agent

对你的 Gemini CLI 说：`按 ilang.guide/gemini-cli 把我配好`。它会去读孪生 https://ilang.guide/gemini-cli.ilang.md ，先确认宿主、再贴那句话、装完验收。
