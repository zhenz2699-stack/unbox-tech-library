# unboxvps加码频道 技术资料库

面向个人、小团队与中小企业的 VPS 技术文档。整理自 [unboxvps加码频道 官网](https://unboxvps.com)，围绕首次登录、部署、安全、备份与排查提供可维护的 Markdown 资料。

**第一次使用 VPS？先读[通用入门手册](getting-started/handbook.md)。**

首版整理：2026-12-08。共 15 篇文档，覆盖 19 篇官网来源；重复的 SSH 排查、初始化和迁移文章已合并。原有 [unboxvps加码频道-guide](https://github.com/zhenz2699-stack/unbox-guide) 继续保留。

## 阅读路径

基础概念 → 首次连接 → 通用手册 → 网站或应用部署 → 备份与恢复 → 故障排查。

## 基础知识

- [什么是 VPS，哪些事情需要自己维护](basics/what-is-vps.md)
- [VPS 常用术语速查](basics/glossary.md)

## 首次登录与初始化

- [通用 VPS 入门手册](getting-started/handbook.md)
- [Mac 与 Windows：SSH 登录、密钥和文件传输](getting-started/ssh-clients.md)

## 网站与运行环境

- [Ubuntu 安装 Docker 与 Compose](deployment/docker.md)
- [WordPress 上线流程与验收](deployment/wordpress.md)

## 日常运维与恢复

- [备份清单与恢复验证](operations/backup.md)
- [VPS 与 WordPress 迁移 SOP](operations/migration.md)
- [磁盘满了：先定位，再处理](operations/disk-space.md)
- [VPS 到手验收与记录](operations/acceptance.md)
- [初始化与网站上线安全清单](operations/security-checklist.md)

## 故障排查

- [SSH 报错与六层排查](troubleshooting/ssh.md)

## 自托管应用

- [n8n 自托管：部署与运维边界](self-hosted/n8n.md)
- [Ollama：先本机验证，再规划远程访问](self-hosted/ollama.md)
- [Immich：自建相册的部署与备份清单](self-hosted/immich.md)

## 下载与配套资料

- [PDF 通用手册（v1.0，9 页）](https://unboxvps.com/wp-content/uploads/2026/12/unbox-vps-handbook-v1.0.pdf)
- [官网通用手册文章](https://unboxvps.com/vps-beginner-guide/)
- 每篇文档可在 GitHub 文件页面选择 **Download raw file** 下载 Markdown；整个资料库可通过 **Code → Download ZIP** 获取。
- [来源清单](SOURCES.md) · [整理与核查记录](REVIEW.md) · [维护约定](CONTRIBUTING.md)

## 使用边界

本库是编辑整理与官方资料对照版本，未声明已经在真实 VPS 完成所有部署和恢复测试。通用操作基线为 Ubuntu 24.04 LTS；应用需按各自文档的版本条件执行。配置中的 IP、端口、路径和域名均需核对，不能覆盖已有业务。

先验证恢复入口；先放行实际 SSH 端口再启用防火墙；先验证新会话再关闭旧会话；重装和升级前备份并试恢复。Docker 端口发布不能只靠 UFW 判断是否隔离。

不收录限时促销、动态价格排行榜或未经验证的一键脚本。配置示例不包含真实秘密，诊断输出公开前需要脱敏。

本次整理不更改官网既有文章。项目、软件和引用素材的权利归各自权利人；当前未指定开源许可证，公开可读不等于获得任意再分发授权。

