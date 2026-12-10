# 更新日志

<<<<<<< Updated upstream
## 2026-12-09 20:19 +08

- 改了什么：通用发布流程的续传一步与保证一条补「优先本机暂存」：中断运行保留的暂存若清单与服务面逐字节一致，直接从暂存上传补建发布主机，不再经服务面的大文件下载路由重下；经验记录的对应蒸馏行与日志同步。
- 为何：本轮补建分支从站点重下 277MB 安装包时连接被重置（该路由在本网络本就不可靠），而暂存里就有同一套产物；重下是把续传押在刚证明不稳的路由上。
- 涉及：references/release-flow.md、memory/pitfalls.md、DEVLOG.md。

## 2026-12-09 20:16 +08

- 改了什么：经验记录补两条蒸馏行与完整日志：发布中途断传会在发布主机留下只含清单的草稿 release，草稿没有 git tag，删除时带 --cleanup-tag 会 422，应不带该 flag 删除后重跑发布脚本走「从站点自有安装包补建」分支；供应商 web 终端的 AI 会在提示行塞一条建议命令，输入前先清行、按输出回读验证。
- 为何：本机首次跑站点双表面发布时安装包上传遇连接 EOF 中断，留下半资产草稿；OrcaTerm 终端提示行出现非输入命令，两者都是本轮实测的新坑。
- 涉及：memory/pitfalls.md、DEVLOG.md。
=======
## 2026-12-10 11:45 +08

- 改了什么：新增当前 Agent 专属说明文件 `antigravity-spec.md`（说明网络发布、SSH、远端回读与工作区外 `local.md` 目标访问需在 Windows 下开启 `BypassSandbox`，并遵循 PowerShell 5.1 命令分隔语法）。
- 为何：用户要求按当前 Agent 规范完成适配；专属适配按规范落到 `antigravity/main` 分支的 `antigravity-spec.md`。
- 涉及：`antigravity-spec.md`（新）、`DEVLOG.md`；其余配套文件无需修改。
>>>>>>> Stashed changes

## 2026-12-09 16:12 +08

- 改了什么：新增通用发版规范 references/release-flow.md（单构建、多面有序、逐面回读、续传、引导、按面留存）；撤下刚写的共享通用发布脚本，改为「脚本按平台自有」归属表（Windows 已有、Mac/Android 用到时写、iOS 走商店 playbook、网页走部署脚本）；枢纽路由、关联记录、双语 README 同步。
- 为何：用户先选「连脚本一起通用化」，看完好处与最差结果分析后反转为「不同类单独管理尤其是脚本」，并澄清分类轴是平台而非产品类别；共享脚本的爆炸半径与单机依赖是最差结果主因。
- 涉及：references/release-flow.md、references/release-channels.md、references/cross-reference.md、SKILL.md、README.md、README-EN.md、DEVLOG.md；删除 scripts/publish-release.ts。

## 2026-12-09 15:52 +08

- 改了什么：通道选择一节新增引导规则：引入新通道的发布必须同时放进当前安装版仍认得的通道（引导拷贝安装包＋清单），否则存量安装版永远发现不了新通道；经验记录补一条蒸馏行与一条完整日志。
- 为何：本轮站点包发布后用户收不到更新——安装版二进制早于通道功能合入，只认本机目录与令牌；把站点包引导拷贝进本机目录后老包立即发现并完成下载预解压。
- 涉及：references/release-channels.md、memory/pitfalls.md、DEVLOG.md。

## 2026-12-09 15:19 +08

- 改了什么：发布流程新增「性能门」一节（流式落盘、无头只量时长指标、读区间结论而非退出码、开跑前说明每轮开页一次）；经验记录补三条蒸馏行与一条完整日志；关联记录、双语 README 功能行同步。
- 为何：本轮带界面改动的发布验收中，性能对照被用户误读为死循环（尾管隐藏进度＋每轮开页），无头跑退出码非零但区间跨零＝无回归信号；属可复用验收步骤，按演进回路沉淀。
- 涉及：references/release-channels.md、references/cross-reference.md、memory/pitfalls.md、README.md、README-EN.md、DEVLOG.md。

## 2026-12-09 11:46 +08

- 改了什么：新增 references/token-lifecycle.md（令牌申请/延长/更换/到期诊断/三处回读验收），全部步骤来自浏览器实测：Edit 与权限编辑均无有效期字段，Regenerate 表单带有效期下拉（默认 30 天）且旧秘密立即失效，故延长＝再生成兼更换；枢纽路由、关联记录、双语 README 功能与调用行、local 模板与本机绑定新增 GITHUB_TOKEN_FILE / GITHUB_TOKEN_EXPIRES 两键同步。
- 为何：用户问令牌申请/延长/更换流程是否有必要写入，拍板三件套全写并要求写完实测；90 天有效期是已知必然故障点。
- 涉及：references/token-lifecycle.md、SKILL.md、references/cross-reference.md、README.md、README-EN.md、local.example.md、local.md（不入库）、DEVLOG.md。

## 2026-12-09 11:32 +08

- 改了什么：技能整体改名 jeffrey-release-ops-skill → jeffrey-product-ops-skill：GitHub 仓库改名、本机技能目录改名、远端地址更新、frontmatter name 与枢纽标题、双语 README 的标题/安装提示词/调用名全部同步；fleet 内无其他技能或规则引用旧名，无需外部指针修复。
- 为何：用户直接指令改名。
- 涉及：SKILL.md、README.md、README-EN.md、DEVLOG.md；仓库与目录名（id 三处一致）。

## 2026-12-09 11:19 +08

- 改了什么：创建技能。薄枢纽 SKILL.md（description 条件自动触发）＋五个 references playbook（发布与通道、自建站点与云基础设施、代理与下载诊断、本机绑定与隐私、演进更新回路）＋关联记录＋演进型经验记录（四条本次运行实测的坑）＋一个完整案例＋双语 README＋类型与忽略规则＋local.example.md 模板；本机真实绑定写入被忽略的 local.md。
- 为何：用户要求把本次实际操过的发布、部署、云服务器、存储流程沉淀成技能，并要一个记录自己云服务器授权与地址的 local 文档；仓库公开、演进型、条件自动均由用户拍板。
- 涉及：SKILL.md、references/ 全部、memory/pitfalls.md、examples/ 两个文件、README.md、README-EN.md、kind.txt、.gitignore、local.example.md、local.md（不入库）。
