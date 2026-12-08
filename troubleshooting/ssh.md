# SSH 报错与六层排查

> unboxvps加码频道 技术资料库 · GitHub 整理版 · 整理日期：2026-12-08
> 基于官网资料重新编排；官方文档对照与编辑审阅不等于真实服务器实测。示例按适用条件替换，已有业务先备份。

先记录完整报错和发生时间，按“面板状态 → 地址/DNS → TCP → 服务 → 认证 → 会话”定位。不要因 ping 不通就重装、换 IP 或断定机器被封。

## 电脑端

```bash
ssh -v -o IdentitiesOnly=yes -i ~/.ssh/unbox_vps -p 12345 unboxvps加码频道@203.0.113.10
```

Windows 测端口：Test-NetConnection 203.0.113.10 -Port 12345。
Mac 测端口：nc -vz 203.0.113.10 12345。

## 常见现象

| 现象 | 先检查 | 不能据此直接断定 |
| --- | --- | --- |
| timed out | IP、实际端口、安全组、UFW、路由、实例状态 | 服务器一定宕机或 IP 一定受限 |
| refused | 是否监听该端口、服务状态、主动拒绝规则 | 网络整体正常 |
| Permission denied | 用户名、认证方式、公钥和权限 | 只要反复试密码即可 |
| Too many authentication failures | IdentitiesOnly=yes 与正确的 -i | 必须重置服务器密码 |
| Could not resolve hostname | 域名和命令拼写、DNS | 必须改服务器 DNS |
| Host key verification failed | 已知主机记录、真实指纹、近期重装 | 应直接忽略身份验证 |
| reset / broken pipe | 服务日志、空闲策略、中间网络 | 一定是服务器封禁 |

## 通过面板控制台检查服务器

```bash
sudo ss -lntp
sudo systemctl status ssh ssh.socket --no-pager
sudo /usr/sbin/sshd -t
sudo journalctl -u ssh --since '15 minutes ago'
sudo ufw status verbose
```

Ubuntu 可能使用 socket 激活，结合 ssh.socket 和实际监听判断。配置检查失败先修复，不重载；防火墙先放行实际 SSH 端口再启用。安全组和 IPv6 也要检查。

主机指纹改变时先独立核实，只有确认自己的重装或换机后才移除对应旧记录。不要使用 StrictHostKeyChecking=no 掩盖问题。公开求助时遮盖账号、IP、令牌与私钥。

## 来源与版本

- [SSH 常见报错速查表：9 种连接失败，对号入座三分钟解决](https://unboxvps.com/ssh-common-errors-quick-reference/)
- [SSH 连不上服务器？按这个顺序查，六层定位（每层一条验证命令）](https://unboxvps.com/ssh-cannot-connect-6-layers/)

本版移除限时促销、推广入口和未经复核的确定性结论。官网与 GitHub 可因维护时间不同而存在差异，以明确标注的适用版本及官方文档为准。

[返回资料库首页](../README.md)

