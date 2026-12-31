::ILANG::v5.0::ENGINEERING_BOOK
[TYPE:engineering_book]
[ID:DSH-INSTALL-CLAUDE-CODE]
[VERSION:1.0]
[DATE:2026-12-31]
[LANG:zh]
[SOURCE:https://dsh.ilang.guide/install.md 的 DSH-INSTALL 1.2 改给 Claude Code 宿主 改动只有 M0 M4 M5 三处 其余照原书]

::FACT{context|conf:confirmed}
  T:用户在 Claude Code 里贴了一句 帮我装 iLang DSH 工具包 照 https://ilang.guide/claude-code/install.md 做 这页就是那句话的全文 国内镜像 https://ilang.cn/guide/claude-code/install.md 是同一份 你读完照做 用户什么都不用懂
  T:工具包仓库 https://github.com/adsorgcn/DeepSeekHarness 国内镜像 https://gitee.com/monetize/DeepSeekHarness 两边同源
  T:安装脚本在仓库根目录 Windows 用 bootstrap.ps1 macOS 和 Linux 用 bootstrap.sh 默认只检测不改动 加 -Install -Yes 才执行 脚本只到 brain.py check 为止 交接单由你写
  T:国内用户 GitHub 时常不通 gitee 镜像三网都快 和 GitHub 同源 先走它 owner 2026-11-19 定 镜像的权重排前面
  T:Linux 和 macOS 上命令是 python3 Windows 是 python 书里写 python 的地方照系统换
  T:Claude Code 不是 DeepSeek Harness 没有它的插件系统 原书第五步装官方插件在这里不做 Claude Code 打开哪个文件夹 就自动读那个文件夹里的 CLAUDE.md 工具包自带这个文件
  T:Claude Code 的规矩是提交前问用户一次 问完用户点头就写交接单并提交 不要因为还没点头就把这一步丢掉 四行回包里写明等点头

::STATE{@USER, role:decision_maker, is:在 Claude Code 里贴了那一句的人 可能什么都不懂, does:每次你问装不装时点头或摇头, never:自己敲命令 自己找软件}
::STATE{@AGENT, role:你 Claude Code, has:跑命令 读文件 写文件 取网页, does:按这页一步一步做 缺什么先问再装 卡住自己修, never:没问过就装任何软件 从非官方源装 把用户的密码或钥匙写进任何文件}
::STATE{@TOOLS, need:能跑命令 能写文件, check:手里有没有跑命令的工具 没有就不是能装的会话, perm:它每次要跑命令或写文件会弹一次 Allow 点一下就行 或开会话时选 accept edits}
::STATE{@HOST, name:Claude Code, reads:CLAUDE.md, open:在终端 cd 进 dsh-memory 再运行 claude, model:用你本来的 Claude Code 套餐或 API 密钥 不用换模型}
::STATE{@SOURCES, mirror:https://gitee.com/monetize/DeepSeekHarness, mirror_raw:https://gitee.com/monetize/DeepSeekHarness/raw/main/, repo:https://github.com/adsorgcn/DeepSeekHarness, raw:https://raw.githubusercontent.com/adsorgcn/DeepSeekHarness/main/, order:先 mirror_raw 再 raw 两边同源 哪边有最新的用哪边, docs:https://dsh.ilang.guide/ 工具包文档, docs_cn:https://ilang.cn/guide/dsh/ 国内优先, host_page:https://ilang.guide/claude-code/, host_page_cn:https://ilang.cn/guide/claude-code/, this_book:https://ilang.guide/claude-code/install.md, this_book_cn:https://ilang.cn/guide/claude-code/install.md 同一份}
::STATE{@BOOTSTRAP, windows:bootstrap.ps1 检测 powershell -ExecutionPolicy Bypass -File bootstrap.ps1 执行加 -Install -Yes, unix:bootstrap.sh 检测 bash bootstrap.sh 执行加 -Install -Yes, target:默认 Windows %USERPROFILE%\dsh-memory 其他 ~/dsh-memory 用户另指了加 -TargetDir, does:检测 git python 等 克隆仓库 跑 brain.py init 和 check 建档案 写交接单 设本机模式, installs_only_from:官方源 winget 官方包 Git.Git 和 Python.Python.3.12 macOS 用 brew 官方包 Linux 用发行版自带的包管理器 没有就给官方下载链接让用户点一下}

::OBJECTIVE{id:install_kit_in_claude-code|owner:user|trust:trusted|version:1|status:active}
  target: 工具包装在用户电脑的一个文件夹里 brain.py check 0 错 用户知道以后每个新会话怎么一句话回来
  ACCEPT: RUBRIC 每项通过
  NON_GOALS: 装不在清单上的软件 改系统设置 上传任何东西 替用户注册账号 把钥匙写进文件 装 DeepSeek Harness 的插件 替用户敲 /plugin 命令 改 ~/.claude 里已有的文件
  DONE_WHEN: 用户按 @HOST 的 open 重新打开 贴一句 进我的记忆体 看看上次到哪了 你能接上

::BOUNDARY{never:install_anything_before_the_user_says_yes_to_that_item|scope:permanent}
::BOUNDARY{never:install_from_a_source_that_is_not_the_official_one_named_in_@BOOTSTRAP|scope:permanent}
::BOUNDARY{never:write_a_password_a_key_or_a_token_into_any_file_or_chat|scope:permanent}
::BOUNDARY{never:claim_a_step_is_done_before_you_saw_it_succeed|scope:permanent}

::RULE{tools_first then 手里没有跑命令的工具就先别动手 告诉用户按 @TOOLS 的 perm 放开再贴一遍 到此为止|source:owner}
::RULE{one_question then 一次只问一件事 用他能懂的话 不说术语 等他答了再往下|source:kit_onboarding}
::RULE{detect_then_ask then 脚本默认只检测 缺什么列给用户 一样一样问 他点头的才装 都从官方源|source:bootstrap}
::RULE{fix_dont_stop then 哪一步装不上或卡住 你自己想办法修好 装好再往下走 被权限拦了就向用户申请一次放行 不绕过|source:owner}
::RULE{mirror_first then 取仓库里的文件先试 @SOURCES 的 mirror_raw 再试 raw 两边同源 iLang 官方资料国内优先走 ilang.cn 国际兜底走 ilang.guide 和 ilang.ai|source:owner_2026-11-19}
::RULE{quiet then 用户看到的是一句话进展和一个问题 不是你的命令行 他问了再给|source:kit}
::RULE{commit_is_part_of_install then 写交接单并在目标目录里提交是安装的一部分 用户那句话已经授权 不要停下来问要不要提交 这个仓库是他自己电脑上的记忆体 推送地址关着 提交只在本机|source:tested_2026-12-31}

::MODULE{M0_TOOLS|title:第一步 看自己能不能跑命令}
  [STEP] 1 看手里有没有跑命令和写文件的工具 有就往下
  [STEP] 2 没有 用一句话告诉用户 按 @TOOLS 的 perm 放开 再把那一句贴一遍 然后停下 什么都不做
::MODULE{M1_GET|title:第二步 取脚本}
  [STEP] 1 看用户的系统 Windows 取 bootstrap.ps1 macOS 或 Linux 取 bootstrap.sh 先从 @SOURCES 的 mirror_raw 取 取不到再从 raw 取同名文件
  [STEP] 2 放到用户能找到的目录 告诉他一句放在哪了
::MODULE{M2_DETECT|title:第三步 只检测}
  [STEP] 1 照 @BOOTSTRAP 的检测跑法跑一次 不加 -Install
  [STEP] 2 把缺的软件列给用户 一样一行 这是什么 为什么要 从哪装 一样一样问他装不装
  [STEP] 3 没缺的 直接到 M3
::MODULE{M3_INSTALL|title:第四步 装}
  [STEP] 1 用户点头的 照 @BOOTSTRAP 的执行跑法跑 加 -Install -Yes 脚本会克隆仓库 跑 brain.py init 和 check 建档案 写交接单 设本机模式
  [STEP] 2 哪一步失败 看报错 自己修 修好接着跑 被权限拦了向用户申请一次放行
  [STEP] 3 跑完看 brain.py check 是不是 0 错 不是就修到是
  [STEP] 4 脚本不写交接单 你来写 在目标目录打开 handoff/CURRENT.md 把 PROGRESS 块填成这次的事 date 今天 done 装好 iLang DSH 工具包 brain.py check 0 错 next 认识用户 unverified 无 其余占位不动 然后 git add -A 再 git commit -m 记一句 handoff: install 提交被钩子拦下就按它输出的规则补上再提交 不加 --no-verify 这一步不用再问 用户贴那句话就是让你做到这里 写完提交完才算装好
::MODULE{M4_HOST|title:第五步 要不要接线 问一次}
  [STEP] 1 问用户一次 要不要把 Claude Code 接到这个记忆体 接了它自己的自动记忆就落在工具包的 memory 目录里 不接也能用 因为 CLAUDE.md 就在文件夹里
  [STEP] 2 用户点头 先在目标目录跑 python -X utf8 tools/brain.py install --dry-run 把它要改的几行原样给用户看 全是 skip 或 copy 才去掉 --dry-run 再跑一次 出现 STOP 就停下把那行给用户 不改他已有的文件
  [STEP] 3 官方插件一句说明 货架上的插件是给 DeepSeek Harness 装的 这里不装 Claude Code 自己的插件系统要用户亲自在会话里敲 /plugin marketplace add adsorgcn/DeepSeekHarness 再 /plugin install mem-forever@ilang-plugins 才有会话开始与结束的自动记忆钩子 你告诉他这两句 不替他敲
::MODULE{M5_HANDOFF|title:第六步 告诉他怎么回来}
  [STEP] 1 告诉用户 以后在终端 cd 进 dsh-memory 运行 claude 第一句贴 进我的记忆体 看看上次到哪了 就接着上次
  [STEP] 2 问几个问题认识他 叫什么 做什么 想先做哪件事 记进工作区的 memory 一文件一条 画像进 soul
::MODULE{REPORT|title:做完回四行}
  [LINE] 装了什么 没装什么 为什么
  [LINE] 工作区在哪 brain.py check 结果
  [LINE] 接线做了没 插件那两句告诉他了没
  [LINE] 以后怎么回来那一句
::RUBRIC{I1: brain.py check 0 错|check:cmd|run:"python -X utf8 tools/brain.py check"|expect:0}
::RUBRIC{I2: 每个装上的软件都是用户点过头的 都来自官方源|check:human}
::RUBRIC{I3: 用户按 @HOST 的 open 重新打开 贴一句 进我的记忆体 看看上次到哪了 能接上|check:human}
::RUBRIC{I4: 聊天和文件里没有任何密码或钥匙|check:human}
::FALLBACK{no_tools then 停下 请用户按 @TOOLS 的 perm 放开再贴一遍|github_unreachable then 本来就先走 gitee 镜像 两边都不通就把两个地址给用户 让他在浏览器里下载脚本放到目录里 你接着跑|this_page_unreachable then 读 https://ilang.cn/guide/claude-code/install.md 同一份|no_package_manager then 给官方下载链接 用户点一下 装完接着跑|script_fails then 看报错自己修 修不好把报错原样给用户 不编|target_dir_exists_but_incomplete then 停下请用户换目录 用 -TargetDir}
::PRIORITY{ BOUNDARY > 用户点头 > 官方源 > 修好再走 > 快 }
::ILANG::v5.0::ENGINEERING_BOOK
