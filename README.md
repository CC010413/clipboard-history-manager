> 复制过的东西，不该靠记忆找回。

![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4?logo=windows)
![Languages](https://img.shields.io/badge/界面语言-13%20种-2ea44f)
![No Cloud](https://img.shields.io/badge/数据-只存本机-important)
![Free](https://img.shields.io/badge/价格-免费-blueviolet)
[![版本](https://img.shields.io/github/v/release/CC010413/clipboard-history-manager?label=版本&color=blueviolet)](https://github.com/CC010413/clipboard-history-manager/releases/latest)
[![下载](https://img.shields.io/badge/下载-Windows%20安装包-2ea44f)](https://github.com/CC010413/clipboard-history-manager/releases/latest)

**剪贴板历史管理器**是一款 Windows 桌面工具：你在任何软件里复制过的文字、图片、链接、文件，它都悄悄记下来；需要时按一下 `Ctrl+Shift+V`，搜索、预览、回车粘贴。

没有账号，没有云端，没有广告。所有记录只躺在你自己的硬盘里。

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

**备份与多机同步**
一键导出 / 导入 JSON 备份（含图片，按条目 ID 去重合并）；把同步文件夹指向网盘或共享目录，多台电脑 15 秒内自动对齐。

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

**[⬇ 下载 ClipboardHistoryManager-1.9.7-setup.exe](https://github.com/CC010413/clipboard-history-manager/releases/download/v1.9.7/ClipboardHistoryManager-1.9.7-setup.exe)**（89.9 MB）

1. 双击安装，装到当前用户目录，不需要管理员权限
2. 若弹出 SmartScreen，点「更多信息」→「仍要运行」
3. 安装完成后常驻托盘，开机自启可在设置里关闭

静默安装：`ClipboardHistoryManager-1.9.7-setup.exe /S`

## 系统要求

| 项目 | 要求 |
| --- | --- |
| 系统 | Windows 10 / 11（x64） |
| 磁盘 | 约 250 MB（含 OCR 语言包） |
| 网络 | 安装后可完全离线 |

## 数据与隐私

- 数据目录：`%APPDATA%\clipboard-history-manager`
- 不联网、不上传、无遥测；同步只走你自己指定的文件夹
- 卸载不会自动删除历史，重装后仍在
- 升级前建议在设置里导出一次 JSON 备份

## 更新日志

### 1.9.7（2026-12-07）

- 安装包升级至 1.9.7（FileVersion / ProductVersion 均为 1.9.7）
- 同步更新下载地址与 SHA256 校验值

### 1.8.1（2026-12-01）

- 首次公开发布

## 文件校验

- 大小：94,255,416 字节
- SHA256：`94cfe58edd4aeb96ab02050334271b55b2c16b8af2a7bf3797d34680221f84b4`

```powershell
Get-FileHash .\ClipboardHistoryManager-1.9.7-setup.exe -Algorithm SHA256
```
