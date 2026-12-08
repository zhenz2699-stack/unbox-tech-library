# Mac 与 Windows：SSH 登录、密钥和文件传输

> unboxvps加码频道 技术资料库 · GitHub 整理版 · 整理日期：2026-12-08
> 基于官网资料重新编排；官方文档对照与编辑审阅不等于真实服务器实测。示例按适用条件替换，已有业务先备份。

## 连接前

从可信面板获取 IP、用户、实际 SSH 端口和恢复入口。本文示例 IP 203.0.113.10、端口 12345 均需替换。电脑端：Mac 打开终端；Windows 打开 PowerShell，运行 ssh -V，未安装时添加 OpenSSH 客户端。

```bash
ssh -p 12345 unboxvps加码频道@203.0.113.10
```

首次连接先通过可信控制台核对主机指纹，再确认。密码输入不显示字符是正常的。Linux VPS 的日常管理使用 SSH，不需要为了“远程桌面”额外安装图形桌面或打开 RDP。

## 生成与验证密钥

在电脑执行，已有同名文件时取消，不覆盖：

```bash
ssh-keygen -t ed25519 -f ~/.ssh/unbox_vps
```

设口令，并加密备份私钥。Mac 用 cat ~/.ssh/unbox_vps.pub，PowerShell 用 Get-Content $HOME/.ssh/unbox_vps.pub 查看公钥。仅复制 .pub 的整行到目标服务器对应用户的 ~/.ssh/authorized_keys，目录权限 700、文件 600，所有者为该用户。

```bash
ssh -i ~/.ssh/unbox_vps -o IdentitiesOnly=yes -p 12345 unboxvps加码频道@203.0.113.10
```

关闭密码或 root 登录之前，按[通用手册](handbook.md)强制验证公钥认证与 sudo。不要在验证前关闭旧会话。

## 上传与下载

以下在电脑的文件目录执行，scp 端口参数为大写 -P：

```bash
scp -i ~/.ssh/unbox_vps -P 12345 ./index.html unboxvps加码频道@203.0.113.10:./index.html
scp -i ~/.ssh/unbox_vps -P 12345 unboxvps加码频道@203.0.113.10:./backup.tar.gz .
```

先上传到家目录，由服务器管理员检查后放入业务目录。Windows 路径含空格时用引号；图形传输工具使用 SFTP，核对主机指纹，避免明文 FTP。下载敏感备份后保存在加密目录，校验散列并试恢复。

## 来源与版本

- [Mac 远程连接搬瓦工 VPS 教程：SSH、密钥免密登录与文件传输（2026）](https://unboxvps.com/connect-bandwagonhost-vps-from-mac/)
- [Windows 远程连接搬瓦工 VPS 教程：SSH、PuTTY、密钥登录与远程桌面（2026）](https://unboxvps.com/connect-bandwagonhost-vps-from-windows/)

本版移除限时促销、推广入口和未经复核的确定性结论。官网与 GitHub 可因维护时间不同而存在差异，以明确标注的适用版本及官方文档为准。

[返回资料库首页](../README.md)

