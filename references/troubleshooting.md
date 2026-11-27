# 汉化不生效 · 排查手册

按顺序逐项检查，绝大多数问题在前两项。

## 1. 旧标签页没重开（最常见，约九成）

油猴脚本在页面加载瞬间注入。安装脚本前已经打开的 GitHub 页面不会因为装了脚本就自动翻译，按 `Ctrl+Shift+R` 强制刷新也常常无效。

**处理**：把 GitHub 标签页整个关闭，重新开一个标签页输入 `github.com`。

## 2.「允许用户脚本」开关没开

Chromium MV3 和用户脚本相关的新安全机制：即使篡改猴已启用，若扩展详情里的「允许用户脚本」关闭，脚本也不会运行。

**处理**：`edge://extensions` → 篡改猴 →「详细信息」→ 打开「允许用户脚本」。站点访问权限设为「在所有网站上」。

## 3. 判断篡改猴是否真的启用

读取 Edge/Chrome 配置文件（**先关闭浏览器**再读，避免读到未落盘的数据）：

```python
import json, os
# 注意：路径随系统与用户名变化，Windows 用 %LOCALAPPDATA%，
# macOS 用 ~/Library/Application Support/Microsoft Edge/Default，
# Chrome 把 "Microsoft Edge" 换成 "Google/Chrome"
base = os.path.expandvars(r'%LOCALAPPDATA%\Microsoft\Edge\User Data\Default')
d = json.load(open(os.path.join(base, 'Secure Preferences'), encoding='utf-8'))
s = d.get('extensions', {}).get('settings', {})
for k, v in s.items():
    name = v.get('manifest', {}).get('name', '')
    if '篡改' in name or 'Tamper' in name:
        print(k, name, 'state=', v.get('state'), 'location=', v.get('location'))
```

- ID 以 `iikmkjmpaadaobahmlepeloendndfphd` 开头 = 篡改猴
- `state=1` 或 `None` = 启用；`state=0` = 被禁用
- `location=1` = 商店安装的普通扩展
- `withholding_permissions=False` 且 `granted_permissions` 含 `userScripts` = 权限完整

## 4. 判断汉化脚本是否安装并启用

脚本存在篡改猴自己的 LevelDB 数据库里（不是普通文件）：

```
%LOCALAPPDATA%\Microsoft\Edge\User Data\Default\Local Extension Settings\<篡改猴ID>\000003.log
```

该文件是二进制，但内容含可读字符串。直接读取并按字节解码，搜索：

- 脚本名：`GitHub 中文化插件`
- 启用标记：`"enabled":true`
- 安装源：`main(nju.edu)` 或 `greasyfork`

若文件中有脚本名且 `"enabled":true`，说明脚本已装且启用，问题多在第 1、2 项。

## 5. 弹出「即将重新安装用户脚本」

这是"重复打开已安装脚本的安装页"触发的提示，不是安装失败。点「取消」即可，脚本保持不变。

## 6. 页面只有部分中文

汉化脚本只翻译界面文字（导航、按钮、菜单、Issues/PR 等），以下保持英文属正常：

- 代码、文件名、提交信息
- README、Issue、评论正文
- 仓库名、用户名

若需要连正文一起翻译，属于 AI 翻译功能，需要用户自行配置 API Key，不在本技能范围内。

## 7. 重启后又变英文

本方案正常情况下重启不会失效。若真的失效：

1. 检查 `edge://extensions` 里篡改猴是否被禁用或消失
2. 检查「允许用户脚本」开关是否被关掉
3. 若之前残留过"开发者模式加载的扩展"或注册表外部扩展，先按 `failed-approaches.md` 清理残留再重装
