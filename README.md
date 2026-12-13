> 复制过的东西，不该靠记忆找回。

![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4?logo=windows)
![Languages](https://img.shields.io/badge/界面语言-13%20种-2ea44f)
![Local First](https://img.shields.io/badge/数据-本地优先-important)
![Free](https://img.shields.io/badge/价格-免费-blueviolet)
![版本](https://img.shields.io/badge/版本-1.9.12-blueviolet)
[![下载](https://img.shields.io/badge/下载-Windows%20安装包-2ea44f)](https://github.com/CC010413/clipboard-history-manager/releases/download/v1.9.12/clipboard-history-manager-1.9.12-setup.exe)

**剪贴板历史管理器**是一款 Windows 桌面工具：你在任何软件里复制过的文字、图片、链接、文件，它都悄悄记下来；需要时按一下 `Ctrl+Shift+V`，搜索、预览、回车粘贴。

默认只把记录放在本机硬盘里，不登录也能完整使用；需要多台电脑对齐时，再主动开启云端同步。没有广告，没有遥测。

## 仓库说明

本仓库是**发布仓库**，只维护版本说明、下载入口、校验信息与问题反馈；应用源代码不公开。安装包不直接提交到 Git，下载以 Releases 或下方 CDN 为准。

## 它解决什么问题

- 刚复制的地址，被下一段文字顶掉了
- 昨天截的图，翻遍文件夹找不到
- 想粘贴纯文本，结果带了一堆网页格式
- 同样的内容反复复制，历史里堆了十几条
- 公司电脑和家里电脑，剪贴板各记各的

## 核心功能

**全类型记录**
文字、图片、链接、网页、富文本、文件分开归类，侧栏一点就能筛。重复内容自动合并，不会刷屏。

**搜索与整理**
全文搜索正文和 OCR 文字；可加标签、写备注、置顶重要记录；按类型分别设置保留条数和天数。

**图片 OCR**
截图里的文字自动识别成可搜索索引。首次使用下载语言包，之后完全离线。

**快速粘贴**
`Ctrl+Shift+V` 呼出快贴面板，键盘选、回车粘；`Ctrl+1–9` 直接粘贴最近九条；右键可「纯文本粘贴」，去掉原格式。

**隐私与加密**
可设主密码，历史与图片以 AES-256-GCM 加密保存；支持来源应用忽略名单，密码管理器、银行客户端的内容不记录。

**本地备份 + 可选云端同步**
一键导出 / 导入 JSON 备份（含图片，按条目 ID 去重合并）；也可以登录云端同步，按文本、图片、链接、网页、富文本、文件选择要同步的类型，并给每台设备设置每日上传上限。

**回收站与恢复**
删除先进回收站，误删可还原；清空前会留快照，不会一键清空无法挽回。

**13 种界面语言**
简体中文、繁體中文、English、日本語、한국어、Español、Русский、Deutsch、Français、Português、Türkçe、Bahasa Indonesia、हिन्दी。切完立即生效，剪贴板内容本身不翻译。

## 快捷键

| 快捷键 | 作用 |
| --- | --- |
| `Ctrl+Shift+V` | 打开快贴面板 |
| `Ctrl+Shift+C` | 打开主窗口 |
| `Ctrl+Shift+P` | 暂停 / 恢复记录 |
| `Ctrl+1–9` | 粘贴最近第 1–9 条 |
| `Ctrl+0` | 粘贴最近第 10 条 |
| `Enter` | 粘贴选中项 |
| `Esc` | 关闭面板 |

## 下载安装

**[⬇ 下载 clipboard-history-manager-1.9.12-setup.exe](https://github.com/CC010413/clipboard-history-manager/releases/download/v1.9.12/clipboard-history-manager-1.9.12-setup.exe)**（89.86 MB）

CDN 备用：[直接下载](https://aka.doubaocdn.com/s/0dkVy6WFTB)

历史版本见 [GitHub Releases](https://github.com/CC010413/clipboard-history-manager/releases)。

1. 双击安装，装到当前用户目录，不需要管理员权限
2. 若弹出 SmartScreen，点「更多信息」→「仍要运行」
3. 安装完成后常驻托盘，开机自启可在设置里关闭

静默安装：`clipboard-history-manager-1.9.12-setup.exe /S`

## 系统要求

| 项目 | 要求 |
| --- | --- |
| 系统 | Windows 10 / 11（x64） |
| 磁盘 | 约 250 MB（含 OCR 语言包） |
| 网络 | 本地功能可完全离线；云端同步需要联网 |

## 数据与隐私

- 本地数据目录：`%APPDATA%\clipboard-history-manager`
- 默认不上传；只有你主动登录云端同步并勾选内容类型后，才会同步对应记录
- 云端支持按设备设置每日上传条数上限，避免无控制地写入
- 无广告、无遥测；卸载不会自动删除本地历史，重装后仍在
- 升级前建议在设置里导出一次 JSON 备份

## 仓库结构

```text
.
├─ README.md                         # 项目介绍、下载与校验
├─ CHANGELOG.md                      # 完整版本更新日志
├─ SECURITY.md                       # 安全问题报告方式
├─ LICENSE                           # 分发条款
├─ .gitignore                        # 忽略安装包、构建产物与本地配置
└─ .github/
   └─ ISSUE_TEMPLATE/
      ├─ bug_report.yml              # 问题反馈表单
      └─ feature_request.yml         # 功能建议表单
```

## 更新日志

### 1.9.12（2026-12-13）

- 云端同步卡片改为双栏控制台：左侧账号/状态/操作，右侧同步内容与额度
- 同步内容改为 2 列 3 行，额度合并成单张卡，每日上传上限内联显示
- 设置面板窄于 520px 时自动折叠为单栏；未登录时仍保持双列表单
- 修复未登录表单输入框内容盒溢出

完整历史见 [CHANGELOG.md](CHANGELOG.md)。

## 反馈

- 安装、运行或界面问题：[问题反馈](https://github.com/CC010413/clipboard-history-manager/issues/new?template=bug_report.yml)
- 新功能或改进建议：[功能建议](https://github.com/CC010413/clipboard-history-manager/issues/new?template=feature_request.yml)
- 安全漏洞：请按 [SECURITY.md](SECURITY.md) 私密报告，不要先开公开 Issue

## 文件校验

- 大小：94,223,955 字节
- SHA256：`f5099a184df31e568854f47248c017c4cbe9a86180f4b6a1b996fa719922e716`

```powershell
Get-FileHash .\clipboard-history-manager-1.9.12-setup.exe -Algorithm SHA256
```
