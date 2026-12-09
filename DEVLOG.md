# 更新日志

## 2026-12-09 11:32 +08

- 改了什么：技能整体改名 jeffrey-release-ops-skill → jeffrey-product-ops-skill：GitHub 仓库改名、本机技能目录改名、远端地址更新、frontmatter name 与枢纽标题、双语 README 的标题/安装提示词/调用名全部同步；fleet 内无其他技能或规则引用旧名，无需外部指针修复。
- 为何：用户直接指令改名。
- 涉及：SKILL.md、README.md、README-EN.md、DEVLOG.md；仓库与目录名（id 三处一致）。

## 2026-12-09 11:19 +08

- 改了什么：创建技能。薄枢纽 SKILL.md（description 条件自动触发）＋五个 references playbook（发布与通道、自建站点与云基础设施、代理与下载诊断、本机绑定与隐私、演进更新回路）＋关联记录＋演进型经验记录（四条本次运行实测的坑）＋一个完整案例＋双语 README＋类型与忽略规则＋local.example.md 模板；本机真实绑定写入被忽略的 local.md。
- 为何：用户要求把本次实际操过的发布、部署、云服务器、存储流程沉淀成技能，并要一个记录自己云服务器授权与地址的 local 文档；仓库公开、演进型、条件自动均由用户拍板。
- 涉及：SKILL.md、references/ 全部、memory/pitfalls.md、examples/ 两个文件、README.md、README-EN.md、kind.txt、.gitignore、local.example.md、local.md（不入库）。
