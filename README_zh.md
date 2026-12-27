# ClashX Meta Tsubasa

基于 [ClashX Meta](https://github.com/MetaCubeX/ClashX.Meta) 的 macOS 菜单栏代理客户端，内置 [mihomo-tsubasa](https://github.com/zhengxiongzhao/mihomo-tsubasa) 定制内核，支持 `type: tsubasa` 出站协议。**这是客户端，不提供节点或服务端，也不是 MetaCubeX 官方发布。**

[English README](README.md)

## 版本与兼容性

| 项目 | 版本 |
| --- | --- |
| ClashX Meta 上游基线 | `v1.4.50`（`MetaCubeX/ClashX.Meta` 的 `meta` 分支），本仓库分支 `feat/tsubasa` |
| 打包内核 | [mihomo-tsubasa-v1.19.36.1](https://github.com/zhengxiongzhao/mihomo-tsubasa/releases/tag/mihomo-tsubasa-v1.19.36.1)（`x86_64` + `arm64` 通用二进制） |
| 内核的 Mihomo 上游基线 | `v1.19.36` |
| Tsubasa 协议库 | [v1.312.25](https://github.com/AFK-in-RL/tsubasa/tree/v1.312.25)，以 mihomo-tsubasa 的 `go.mod` 为准 |
| 线协议 | [Version 2](https://github.com/AFK-in-RL/tsubasa/blob/v1.312.25/PROTOCOL.md)，不兼容 Version 1 |
| 最新发布 | `clashx-tsubasa-v1.4.50.1` |

`v1.4.50` 是 ClashX Meta 的上游版本，不是 Tsubasa 或内核版本号。Tsubasa 节点参数、服务端部署和排错说明以 [mihomo-tsubasa README](https://github.com/zhengxiongzhao/mihomo-tsubasa) 为准。

## 与上游 ClashX Meta 的差异

- **内置 tsubasa 内核**：`install_dependency.sh` 从 `zhengxiongzhao/mihomo-tsubasa` 的 release 下载 darwin `arm64` / `amd64` 内核，`lipo` 成通用二进制后打包进 App，不需要另外运行 Yamabiko。
- **支持 `type: tsubasa` 节点**：可直接放进现有的策略组，按域名、IP 或进程分流。
- **内核更新来源**：设置中的内核更新按钮改为从 `mihomo-tsubasa` 的最新 release 下载，不再指向上游 `mihomo` 的 `Prerelease-Alpha`。
- **发布与同步**：不维护上游的 Sparkle 更新分支。每周五 13:00（Asia/Shanghai）自动检查 `MetaCubeX/ClashX.Meta` 最新 release；有更新时需在 Actions 的 `upstream-sync` 环境批准后合并到 `feat/tsubasa`，随后构建并发布 `clashx-tsubasa-v<上游版本>.<序号>`。
- **签名**：release 为 ad-hoc 签名（`CODE_SIGN_IDENTITY="-"`），未做 Apple 公证；首次打开可能需要在「系统设置 → 隐私与安全性」中放行。

## 安装

从 [Releases](https://github.com/zhengxiongzhao/ClashX.Meta/releases) 下载最新的 `clashx-tsubasa-v*` 发布包（zip 内含 `ClashX Meta.app`），解压后拖入「应用程序」。

## 使用 Tsubasa 节点

默认配置目录是 `$HOME/.config/clash.meta`，默认配置文件名是 `config.yaml`。在配置里加入 `tsubasa` 节点即可：

```yaml
proxies:
  - name: TS-01
    type: tsubasa
    server: 203.0.113.10
    port: 15300
    password: 'replace-with-a-long-random-password'
    udp: true

proxy-groups:
  - name: Proxy
    type: select
    proxies: [TS-01, DIRECT]

rules:
  - MATCH,Proxy
```

`tsubasa://` 分享链接、`max-rate` / `cc` / `hop` / `transport` 等字段以及常见问题请查看 [mihomo-tsubasa README](https://github.com/zhengxiongzhao/mihomo-tsubasa)。TUN 模式在 ClashX Meta 菜单中开关；Tsubasa 节点是否转发应用的 UDP 流量由节点的 `udp` 控制（即使 `udp: false`，仍通过 UDP 连接服务端）。

## 构建

- 安装 gh：
  ```
  brew install gh
  ```
- 下载内核与依赖（默认取 mihomo-tsubasa 最新 release，也可以指定版本 tag）：
  ```
  bash install_dependency.sh
  # 或指定版本
  bash install_dependency.sh mihomo-tsubasa-v1.19.36.1
  ```
- 用 Xcode 打开 `ClashX.xcodeproj` 编译运行，或命令行 archive：
  ```
  xcodebuild archive -project ClashX.xcodeproj -scheme 'ClashX Meta' -archivePath archive/ClashX.xcarchive CODE_SIGN_IDENTITY="-"
  ```

## 配置

默认配置目录是 `$HOME/.config/clash.meta`。

默认配置文件名是 `config.yaml`。你也可以使用自定义配置名，并在菜单的 `Config` 栏中切换配置。

更多细节请查看 [Mihomo wiki](https://wiki.metacubex.one/)。

## 进阶配置

### 修改 ClashX 端口

请修改 ClashX 生成的 `config.yaml`，不要修改你自己创建或下载的其他配置文件。自定义配置文件里的 `General` 相关设置会被忽略。修改后重新启动 ClashX 生效。

### 修改状态栏图标

把图标文件放到 `~/.config/clash.meta/menuImage.png`，然后重启 ClashX。

### 修改默认系统忽略列表

- 菜单 -> Config -> Setting -> Bypass proxy settings for these Hosts & Domains

### URL Schemes（可能不可用）

- 使用 URL Scheme 导入远程配置

  ```
  clash://install-config?url=http%3A%2F%2Fexample.com&name=example
  ```

- 使用 URL Scheme 重新加载当前配置

  ```
  clash://update-config
  ```

## FAQ

- Q: 如何获取外网 IP 的 shell 命令？  
  A: 点击 ClashX 菜单图标，然后按 `Option-Command-C`

## 关闭 ClashX 通知

1. 在系统设置中关闭 ClashX 的通知权限。
2. 在菜单栏 -> Config -> More Settings 中勾选减少通知。

注意：强烈不建议这么做，这可能导致 ClashX 的很多重要错误提醒无法显示。

## 全局快捷键
- 在菜单栏 -> Config -> More Config 中，自定义对应功能的快捷键。（需要 v1.2.6 之后的版本）
- 使用 AppleScript 设置，详情见 [全局快捷键](Shortcuts.md)

## 来源与许可

本仓库基于 [MetaCubeX/ClashX.Meta](https://github.com/MetaCubeX/ClashX.Meta)，原项目采用 [AGPL-3.0](LICENSE)。内置内核来自 [zhengxiongzhao/mihomo-tsubasa](https://github.com/zhengxiongzhao/mihomo-tsubasa)（基于 [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo)，GPL-3.0）；[Tsubasa](https://github.com/AFK-in-RL/tsubasa) 采用 [PolyForm Noncommercial 1.0.0](https://github.com/AFK-in-RL/tsubasa/blob/v1.312.25/LICENSE)，仅限非商业用途。分发集成内核前请核实许可兼容性和授权要求。

- ClashX / ClashX Pro / ClashX Meta 只是一个代理工具，不提供任何代理服务器。
- 本仓库是个人定制分支，没有官网；任何声称是本仓库官方站点的都是骗子。
