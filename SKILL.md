---
name: github-chinese-userscript
description: 让 GitHub 网页界面稳定显示中文，且重启浏览器后依然有效。通过官方商店安装篡改猴（Tampermonkey）脚本管理器，再加载 maboloshi/github-chinese 汉化脚本实现。当用户提出"GitHub 汉化""GitHub 界面中文""GitHub 看英文看不懂""GitHub 中文化插件""汉化失效/重启变回英文"等需求时使用本技能。适用于 Chrome / Edge 等 Chromium 内核浏览器，尤其适合需要持久化、不依赖开发者模式的场景。
agent_created: true
---

# GitHub 汉化（油猴脚本持久化方案）

## Overview

让 GitHub 界面文字（导航、按钮、菜单、Issues、PR 等）显示中文，且重启浏览器后依然生效。方案核心是**从官方商店安装脚本管理器 + 加载社区汉化脚本**，两者均为正规渠道，规避了本地扩展被浏览器拦截或清除的问题。

代码、README 正文、评论内容**故意不翻译**，只汉化界面文字，属正常设计。

## When to use

- 用户想让 GitHub 界面变中文
- 用户的汉化扩展重启浏览器后失效
- 用户遇到"此扩展不是来自任何已知来源""扩展被禁用"等汉化相关问题
- 用户想找稳定、持久的 GitHub 汉化方法

## 关键原则：先判断场景

按用户当前状态选择起点，避免重复劳动：

| 用户状态 | 处理方式 |
|---|---|
| 干净环境，从未装过 | 从 Step 1 完整走一遍 |
| 已装篡改猴但没汉化 | 从 Step 3 开始 |
| 已装脚本但没生效 | 直接看 Step 5 和 `references/troubleshooting.md` |
| 之前用过"开发者模式加载扩展"且重启失效 | 先按 `references/troubleshooting.md` 清理旧扩展，再走本方案 |
| 明确要求"不要你操作，告诉我步骤" | 只输出清晰的分步文字指引，不做桌面自动化 |

## Workflow

### Step 1：安装脚本管理器（篡改猴）

1. 打开浏览器的扩展商店：
   - Edge：`https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd`
   - Chrome：搜索框内搜索 "Tampermonkey"
2. 认准开发者 **Jan Biniok**、带官方推荐徽章的正规扩展，点「获取 / 添加扩展」。
3. 装好后浏览器工具栏出现猴子图标。

> 不要装测试版（Beta）或 Legacy 版，也不要装名字相近的仿冒扩展。

### Step 2：打开「允许用户脚本」开关（最易漏）

Chromium MV3 下此开关默认可能关闭，不开则脚本根本不运行。

1. 地址栏输入 `edge://extensions`（Chrome 用 `chrome://extensions`）。
2. 找到篡改猴 →「详细信息」。
3. 打开「**允许用户脚本**」开关（此扩展能运行未经商店评审的代码）。
4. 站点访问权限保持「在所有网站上」。

### Step 3：安装汉化脚本

1. 打开脚本主页：`https://greasyfork.org/zh-CN/scripts/435208`（作者 maboloshi）。
2. 点「**安装此脚本**」→ 弹窗点「**确认安装**」。
3. 网络不通时改用国内镜像，直接在地址栏粘贴以下地址回车，篡改猴会自动弹出安装框：
   ```
   https://mirror.nju.edu.cn/github-chinese/main(nju.edu).user.js
   ```
4. 若弹出「即将重新安装用户脚本」，说明脚本已安装，点「取消」即可，无需重装。

### Step 4：强制让脚本注入

油猴脚本只在页面**加载瞬间**注入。安装前已打开的 GitHub 标签页不会自动生效。

1. 把已打开的 GitHub 标签页**整个关掉**（不是刷新）。
2. 重新打开新标签页，输入 `github.com` 回车。
3. 看到「主页 / 动态 / 请键入 / 去搜索」等中文即成功。

### Step 5：验证与排错

若仍是英文，按 `references/troubleshooting.md` 逐项排查。必要时用其中的方法确认篡改猴与脚本的实际安装/启用状态。

每次交付前提醒用户：**重启一次浏览器验证**。本方案重启后应保持中文。

## 不要采用的方案

以下方法在本场景已被验证失败，除非用户明确要求，否则不要尝试。详细原因见 `references/failed-approaches.md`：

- 用"开发者模式 → 加载已解压的扩展"加载本地扩展文件夹（重启即被清除）
- 打包本地 CRX 拖拽安装（Edge 116+ 拒绝，报 `CRX_REQUIRED_PROOF_MISSING`）
- 安装 Edge 商店里名字叫「GitHub 中文翻译」的第三方扩展（可能与新版本 Edge 不兼容）
- 用注册表把扩展伪装成正式扩展（被标记"来源不明"，开关锁死无法启用）

## 环境与操作约束

- 部分 Windows 环境禁用了 `reg.exe` 与 PowerShell `Add-Type`；写注册表可改用 Python `winreg`。
- 自动化操作浏览器界面（截图、点击）常因窗口焦点、DPI 缩放不稳定而失败。用户明确表示"不懂"或"不用你操作"时，优先输出**可直接照做的分步文字指引**，必要时用示意图辅助，不要反复尝试桌面自动化。
- 截图确认效果时，注意 Edge 窗口可能无法被激活到前台，导致截到错误窗口。

## References

- `references/troubleshooting.md`：脚本没生效时的逐项排查、状态确认方法
- `references/failed-approaches.md`：四种失败方案的具体原因与错误表现
