# 整理与核查记录

日期：2026-12-08。

## 收录范围

从官网 166 篇已发布文章的标题与分类中筛选，读取 19 篇技术来源，整理为 15 篇文档；不是官网全量镜像。SSH、初始化和迁移的重叠内容合并，普通概念、部署和维护按目录导航。

## 已调整的问题

- 去掉限时标题、推广链接、固定价格与无证据的速度和成功率保证。
- 不保留“ping 不通就是被封”“一次测速证明超售”“某个 IP 段证明线路”等判断。
- Docker 改为官方 APT 源安装，补充发布端口与 UFW 边界；不建议随意赋予 docker 组权限。
- WordPress 使用受支持组件，先验证 HTTPS 再输入密码；不延续旧版一键安装脚本。
- 迁移增加写入控制、最终同步与新数据回滚，不承诺零停机和零丢失。
- n8n 不关闭安全 Cookie，不公网明文初始化；指向当前官方 Compose 路径，保留密钥与完整数据的备份边界。
- Ollama 去掉未验证的性能与漏洞统计，改为回环监听和 SSH 隧道验证；不照搬不能连通的容器回环配置。
- Immich 按当前官方要求提示内存、架构与匹配模板；不保留仅文件同步和固定服务名导出的简化备份命令。

## 核查依据

- https://docs.docker.com/engine/install/ubuntu/
- https://docs.docker.com/engine/network/packet-filtering-firewalls/
- https://wordpress.org/about/requirements/
- https://docs.n8n.io/deploy/host-n8n/install-options/install-using-docker-compose.md
- https://docs.n8n.io/hosting/configuration/configuration-examples/webhook-url/
- https://docs.ollama.com/linux
- https://docs.ollama.com/faq
- https://docs.immich.app/install/requirements/
- https://docs.immich.app/install/docker-compose/
- https://docs.immich.app/administration/backup-and-restore/

## 验证层级

完成官网来源读取、内容重编、关键官方资料对照、文件与相对链接检查。未在真实 VPS 运行全部命令，未签发证书、执行数据库恢复或压测；不将整理日期当成所有软件的实测日期。

应用快速变化时优先链接官方部署流程，而不是维护未经测试的 Compose 副本。没有加入自动执行部署的 GitHub Actions，也没有放入真实凭据。

