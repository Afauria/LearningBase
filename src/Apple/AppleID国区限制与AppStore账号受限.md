# Apple ID 国区限制与 App Store 账号受限踩坑记录

## Apple ID 国区限制

**问题**：App Store 会受国家或地区限制，国区账号无法下载海外 App，例如 WhatsApp、X、Telegram 等。

**卡点**：修改 Apple ID 国家或地区时，需要填写银行卡。

**解决**：

1. 打开 App Store 账号设置。
2. 将国家或地区切换到印度。
3. 付款方式选择“Net Banking”，银行下拉任选一家，不需要绑定银行卡。
4. 其余信息随便填写即可。
5. 修改完地区后，即可搜索到海外 App。

**原理**：印度区付款方式为余额、Net Banking（仅限充值）和 UPI。选择 Net Banking 时，Apple 只校验到“选一家银行”，不填账号，所以能绕过绑卡。

## App Store 提示「您的帐户已在 App Store 和 iTunes 中被禁用」

**现象**：iPhone 上的 App 提示需要更新，在 App Store 更新或下载时提示「您的帐户已在 App Store 和 iTunes 中被禁用」。

**背景**：原账号是国区账号，无法下载 App，于是通过临时 Apple ID 下载了一批 App。临时 Apple ID 过期后，这些 App 无法更新。

**原因**：

1. App Store 搜索不到该 App——需要先解决国区限制。
2. 能搜索到其他 App，说明账号本身未被禁用，但下载受限；App 绑定了下载时使用的 Apple ID，更新需要用相同的 Apple ID。

### 方案

**A. ipatool + ideviceinstaller（不卸载、不丢数据）**

```bash
# Mac 电脑安装开源工具
brew install ipatool
brew install libimobiledevice
brew tap JasonTaurin/ideviceinstaller
brew install ideviceinstaller

# 登录 Apple ID
ipatool auth login -e 邮箱 -p 密码
# 下载 App
ipatool search "App名" --limit 5
ipatool download -b <bundleID> --purchase -o app.ipa
# 将 App 安装到手机上，需连接数据线
ideviceinstaller install app.ipa
```

**B. iMazing（需付费许可证）**

Manage Apps → 选中 App → 安装/更新（需付费）。

**C. 卸载 + 新账号重装**

会丢数据，需要重新登录；海外 App 的验证短信可能收不到。

可以用两个手机：

1. A 设备能登录，打开 App 后到出现更新提示前有一段间隔，可以扫码登录 B 设备。
2. A 设备卸载 Telegram，重新安装。
3. 重新用 B 设备扫码登录 A 设备。或者选择发送短信验证，Telegram 会优先发送到 B 设备的会话（不一定成功），不需要通过短信接收。

**D. iOS 原生「卸载 App」保留数据（方案 C 的安全版）**

设置 → 通用 → iPhone 储存空间 → App →「卸载 App」（灰色云朵图标，非「删除」）→ App Store 重新下载。
