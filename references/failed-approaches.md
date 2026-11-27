# 已验证失败的四条路（不要重复踩）

以下方案都在真实环境（Windows + Edge 158）尝试过并失败。除非场景变化，否则不要采用。

## 1. 开发者模式加载本地扩展文件夹

**做法**：`edge://extensions` → 开开发者模式 →「加载已解压的扩展程序」→ 选扩展目录。

**表现**：刚装完生效，界面变中文。但**重启浏览器后扩展被清除**，界面变回英文。

**原因**：Chromium 系浏览器对"未打包扩展"每次启动都重新校验并弹提示，一旦被自动处理就移除，无法持久化。

## 2. 本地 CRX 拖拽安装

**做法**：用 `msedge.exe --pack-extension` 把扩展打包成 CRX，拖进扩展页安装。

**表现**：报错 `CRX_REQUIRED_PROOF_MISSING`——"无法加载此扩展程序"。

**原因**：Edge 116 起拒绝本地签名的 CRX，必须由商店签名。浏览器版本越新限制越严。

## 3. Edge 商店的第三方「GitHub 中文翻译」扩展

**做法**：从 Edge 加载项商店装现成的汉化扩展（如作者"二向箔批发商"的扩展）。

**表现**：页面提示"无法安装此扩展程序，因为与您的浏览器版本不兼容"。

**原因**：该类扩展较旧，manifest 或 API 与新版本 Edge（158+）不兼容。商店页面可用不代表能装。

## 4. 注册表伪装成正式扩展

**做法**：写 `HKCU\Software\Microsoft\Edge\Extensions\<扩展ID>` 的 `update_url`，配合本地 HTTP 服务托管 CRX 与 update.xml，让 Edge 启动时自动安装为"外部扩展"。

**表现**：Edge 确实拉取并装进了配置（profile 里能看到 `location=6`），但扩展卡片显示「**此扩展不是来自任何已知来源，可能是在你不知情的情况下添加的**」，开关为灰色，无法启用。

**原因**：Edge 对来源不明或 update_url 指向本地地址（`http://127.0.0.1`）的外部扩展一律锁定。此路不通。

**清理方法**（若已残留）：

```python
import winreg, json, os, shutil
eid = 'kkmgadoiopmgnbejgfpgmfgkommooldp'  # 外部扩展的 ID
winreg.DeleteKey(winreg.HKEY_CURRENT_USER, 'Software\\Microsoft\\Edge\\Extensions\\' + eid)
base = os.path.expandvars(r'%LOCALAPPDATA%\Microsoft\Edge\User Data\Default')
for fn in ('Secure Preferences', 'Preferences'):
    p = os.path.join(base, fn)
    d = json.load(open(p, encoding='utf-8'))
    d.get('extensions', {}).get('settings', {}).pop(eid, None)
    with open(p, 'w', encoding='utf-8') as f:
        json.dump(d, f, ensure_ascii=False, separators=(',', ':'))
shutil.rmtree(os.path.join(base, 'Extensions', eid), ignore_errors=True)
```

> 注意：不同机器上外部扩展的 ID 可能不同，清理前先从 `Secure Preferences` 中按 `location=6` 和扩展名定位真实 ID。

## 通用教训

- 浏览器扩展的"能装进配置"不等于"能用"，最终要看开关是否可启用、脚本是否真运行。
- 面对"重启失效"，优先换到**商店签名扩展 + 脚本管理器**体系，不要在本地打包/注册表的路上反复尝试。
- 判断成败要以**用户实际看到的界面**为准，配置层面的"注册成功"不能作为完成依据。
