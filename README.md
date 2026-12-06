# 热点领航 HotspotPilot · 下载页

手机连上电脑开的 Windows 移动热点后，流量走你导入的固定出口节点出去，
本机自己的上网行为完全不变。

**这个仓库只放下载。** 不含源码、不含账号密码、不含任何节点信息。
全部内容就是本文件、`latest.json`，以及 Releases 里的安装包。

## 下载

最新版在 Releases 页：<https://github.com/meiyoume/hotspot-pilot-release/releases/latest>

- 完整分享包（推荐）：`HotspotPilot-2.0.4-Win10-Win11-x64.zip`
- 只有 exe：`HotspotPilot.exe`（第一次用建议还是下 zip）

系统要求：Windows 10 2004（build 19041）及以上 / Windows 11，64 位。
接管热点需要管理员权限：右键 exe「以管理员身份运行」。

## 怎么用

1. 解压到一个**有写权限**的目录，别放 `Program Files`。
2. 双击 `生成节点包.cmd`，粘贴商家给的那一行，回车，生成 `node.dat`。
   也可以先开程序，在「节点」里粘贴后点「保存节点」。
3. 打开 Windows 设置 → 网络和 Internet → 移动热点，把开关打开。
   本程序不替你开热点，只接管它的流量。
4. 右键 `HotspotPilot.exe` → 以管理员身份运行，点「一键开启热点专线」。
5. 手机连上这个热点即可。

想确认真的生效：看界面上的状态灯，绿色表示已有连接在走节点。

## 校验安装包

PowerShell 里算一遍：

```powershell
Get-FileHash .\HotspotPilot-2.0.4-Win10-Win11-x64.zip -Algorithm SHA256
```

把这个哈希和 `latest.json` 里的 `sha256` 对比，一致才装。
不一致说明文件在传输中被改过，不要运行。

当前版本：

```text
version : 2.0.4
size    : 4560627 bytes
sha256  : aeb4494ac537719381b129ed6d8fc949a7c6b22b3c7792ddba9f5d5c116835f6
```

## 它能做什么、不会做什么

- **不写系统路由表。** 只拦热点网卡（`192.168.137.0/24`）的转发流量。
- **不影响本机上网。** 本机流量完全不动，可以和其它代理软件同时开。
- **不会把你断网。** 强杀进程也不留路由残留：它本来就没改过路由表。
- **手机 DNS 不泄漏。** 手机侧 DNS 被接到网关，在隧道内用 DoH 解析。

## 内置更新

程序里「检查更新」读的就是本仓库的 `latest.json`：
主地址 `cdn.jsdelivr.net`，备用 `raw.githubusercontent.com`，两个并发取。
启动时的静默检查默认**关闭**，需要你自己在「高级设置」里打开。

更新时会校验 SHA-256，替换前留备份，新版起不来会自动回滚。
