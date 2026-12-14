# 连界 ToConnect

**连界 ToConnect** 是一款企业级安全远程接入（VPN）客户端，基于 AnyConnect / OpenConnect 协议，
同时提供 **Windows / Android / macOS / Linux** 四端，四端版本号统一、同一版本同日发布。

![平台](https://img.shields.io/badge/platform-Windows%20%7C%20Android%20%7C%20macOS%20%7C%20Linux-lightgrey)

> **本仓库是「发布仓库」。**
> 这里只托管各平台**已构建好的安装包**（见 [Releases](../../releases)），
> **不包含任何源代码**。源代码仓库为私有仓库，不对外公开。
>
> 客户端内置的「检查更新」功能，就是读取本仓库最新 Release 的版本号并跳转到本页下载。

---

## 下载安装

前往 **[最新版本 Releases](../../releases/latest)**，在同一个版本标签下选择对应平台的安装包。

| 平台 | 安装包 | 说明 |
|---|---|---|
| **Windows** | `ToConnect-Windows-<版本>-x64.exe` | 双击按向导安装（需管理员权限） |
| **Android** | `ToConnect-Android-<版本>-universal.apk` | 通用包，含 4 种 ABI；安装时需允许「未知来源应用」 |
| **macOS**（Apple 芯片） | `ToConnect-macOS-<版本>-arm64.dmg` | M 系列芯片 |
| **macOS**（Intel） | `ToConnect-macOS-<版本>-x64.dmg` | Intel 芯片 |
| **Linux**（免安装） | `ToConnect-Linux-<版本>-x64.AppImage` | `chmod +x` 后直接运行 |
| **Linux**（Debian 系） | `ToConnect-Linux-<版本>-x64.deb` | `sudo dpkg -i` |
| **Linux**（RedHat 系） | `ToConnect-Linux-<版本>-x64.rpm` | `sudo rpm -i` |

### 平台注意事项

- **macOS**：未做 Apple 公证（ad-hoc 签名），首次打开若提示「无法验证开发者」，
  请在「应用程序」里 **右键 → 打开 → 打开**，或执行
  `sudo xattr -dr com.apple.quarantine /Applications/ToConnect.app`。
  首次点击「登录」时会弹出系统授权框（输入管理员密码），用于注册 VPN 内核系统服务，之后不再需要。
- **Linux**：首次点击「登录」时会弹出 polkit 图形授权框（输入当前用户密码），
  用于把 VPN 内核注册成 systemd 服务，之后不再需要。
  托盘图标依赖桌面环境的 StatusNotifier / AppIndicator 支持（GNOME 需安装 AppIndicator 扩展）。
- **Android**：安装时需允许「安装未知来源应用」。通用包已内置
  `arm64-v8a` / `armeabi` / `x86` / `x86_64` 四种 ABI，主流真机与模拟器均可安装。

---

## 主要功能

- 账号密码登录，**自动探测用户所属组**（无需手动选组）
- 记住密码（系统安全存储加密：DPAPI / Keychain / libsecret / Android Keystore）
- 自动连接、多服务器管理（内置主备服务器）
- 分流 / 全局模式，连接中可切换
- 全局模式 DNS（`8.8.8.8` / `1.0.0.1`）
- 服务器证书真校验 + 指纹 TOFU 兜底（证书变化即阻断）
- 实时延迟、上传 / 下载速率统计、连接日志
- 用户门户、托盘 / 菜单栏常驻
- **检查更新**（读取本仓库最新版本并跳转下载）

---

## 版本约定

- 版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)（`MAJOR.MINOR.PATCH`），Tag 形如 `v1.5.0`。
- **四端版本强制统一**：Windows / Android / macOS / Linux 使用同一版本号，
  在**同一个 Release 标签**下同时挂载四端全部安装包。

---

## 关于

- 服务端：RemLink Server。
- 第三方组件：桌面端内核为 MIT 许可；Android 端 `libopenconnect` / `libstoken` 为 LGPL-2.1。
