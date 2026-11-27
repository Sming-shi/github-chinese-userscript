# GitHub 汉化助手（油猴脚本持久化方案）

让 GitHub 网页界面稳定显示中文，且**重启浏览器后依然有效**。

这是一个 [WorkBuddy](https://www.workbuddy.cn/) Skill，也可作为独立教程阅读。

## 为什么写这个

网上常见的 GitHub 汉化方法各有坑：开发者模式加载的扩展重启就被清除、本地 CRX 被 Edge 拒绝、注册表伪装扩展被标记"来源不明"锁死。本方案经过实测，用**官方商店扩展 + 油猴脚本**规避了全部这些问题。

## 方案概览

| 步骤 | 做什么 | 关键点 |
|---|---|---|
| 1 | 官方商店安装篡改猴（Tampermonkey） | 认准开发者 Jan Biniok |
| 2 | 打开「允许用户脚本」开关 | MV3 下默认可能关闭，最易漏 |
| 3 | 安装 [GitHub 中文化插件](https://greasyfork.org/zh-CN/scripts/435208) | 网络不通时用南大镜像 |
| 4 | 关掉旧 GitHub 标签页重新打开 | 脚本只在页面加载瞬间注入 |
| 5 | 重启浏览器验证 | 应仍保持中文 |

详细步骤见 [SKILL.md](SKILL.md)。

## 文件结构

```
.
├── SKILL.md                          主流程、触发场景、失败方案警示
├── references/
│   ├── troubleshooting.md            脚本没生效时的逐项排查与状态确认
│   └── failed-approaches.md          四条失败路径的原因与错误表现
└── README.md                         本文件
```

## 作为 WorkBuddy Skill 使用

把整个文件夹放到 `~/.workbuddy/skills/` 下即可，之后提到"GitHub 汉化""GitHub 看英文看不懂"等需求会自动触发。

## 适用范围

- Chrome / Edge 等 Chromium 内核浏览器
- 只汉化界面文字（导航、按钮、菜单、Issues、PR）；代码、README 正文、评论内容故意不翻译

## 许可

教程内容可自由分享、转载，请保留出处。
