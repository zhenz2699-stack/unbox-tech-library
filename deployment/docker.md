# Ubuntu 安装 Docker 与 Compose

> unboxvps加码频道 技术资料库 · GitHub 整理版 · 整理日期：2026-12-08
> 基于官网资料重新编排；官方文档对照与编辑审阅不等于真实服务器实测。示例按适用条件替换，已有业务先备份。

适用：全新 Ubuntu 24.04 LTS、具备 sudo 权限。已有 Docker、Podman、Kubernetes 或业务容器时，先盘点版本、卷和备份，不执行卸载或清空目录。Docker 官方便捷脚本面向开发测试，本版改为官方 APT 源方案。

## 安装

在服务器逐段执行，错误时停止。按真实系统检查 /etc/os-release，不适用于 Debian：

```bash
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

创建 /etc/apt/sources.list.d/docker.sources，Ubuntu 24.04 的内容如下；架构示例为 amd64，ARM64 机器改为 arm64：

```text
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: noble
Components: stable
Architectures: amd64
Signed-By: /etc/apt/keyrings/docker.asc
```

```bash
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo docker run --rm hello-world
sudo docker compose version
```

安装来源、支持系统及冲突包处理以[Docker 官方安装说明](https://docs.docker.com/engine/install/ubuntu/)为准。网络或源报错时先定位，不混装其他来源的同类包。

## 权限与网络

加入 docker 组基本等于获得 root 级控制能力，不为图方便给任意账户加组。示例继续用 sudo。

容器发布端口可能绕过 UFW，不能以“UFW 没放行”证明容器不可达。反代在宿主机时优先绑定回环地址，例如 127.0.0.1:5678:5678；云防火墙只开放实际业务入口。Docker 网络策略见[官方防火墙说明](https://docs.docker.com/engine/network/packet-filtering-firewalls/)。

## 验收与维护

- 记录 Docker / Compose 版本、镜像版本或 digest、配置位置、卷与备份位置。
- 使用 Compose 文件管理服务，部署前运行 sudo docker compose config --quiet；不要公开可能包含秘密的完整配置输出。
- 为生产选择明确版本，升级先备份和试恢复，检查发行说明与迁移要求。
- 不盲目运行 docker system prune --volumes 或 docker compose down -v。
- Swap 不能替代内存，监测 OOM 和实际峰值后决定扩容。

## 来源与版本

- [搬瓦工 VPS 快速部署 Docker 与 Docker Compose 生产环境实操教程](https://unboxvps.com/bandwagonhost-docker-installation-guide/)

本版移除限时促销、推广入口和未经复核的确定性结论。官网与 GitHub 可因维护时间不同而存在差异，以明确标注的适用版本及官方文档为准。

[返回资料库首页](../README.md)

