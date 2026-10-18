# Passkey 支持范围与使用指南

更新日期：2026-10-18。

**Linkarium 当前仅支持并验证了 Windows 上的 Passkey，以及 Android Chrome 中的 Google 密码管理工具。** 其他系统、浏览器和密码管理器尚未列入支持范围。

## 兼容性

| 环境 | 当前状态 | 验证范围 |
| --- | --- | --- |
| Windows 上的 Passkey | 已验证支持 | 在 Windows 实机完成 Passkey 创建和登录 |
| Android Chrome ＋ Google 密码管理工具 | 已验证支持 | Android 15、Chrome 155.0.8059.79；创建新 Passkey，退出后使用同一凭据重新登录 |
| 小米密码管理器 | 当前不支持 | 本次 Android 15 测试中，Chrome 和 Firefox 均在解析小米返回结果时失败，网站未完成登记 |
| Android Firefox ＋ Google 密码管理工具 | 尚未验证 | 不包含在此次 Google 真机验收中 |
| iOS、macOS、Linux、其他密码管理器及独立安全密钥 | 尚未验证 | 尚未列入当前支持范围 |

Windows 的验证结果不代表所有 Windows 浏览器和认证器组合均已逐一测试。手机自带的小米浏览器不在支持范围内。

网站使用标准 WebAuthn 接口；符合标准的接口设计不等于已验证所有平台或密码管理器。

## Windows 使用

1. 在服务器电脑本机使用启动终端提供的 `localhost` 地址；启用局域网 HTTPS 后，使用终端提供的统一 HTTPS 域名。
2. 首次配置时，输入服务器启动终端生成的新登记码，创建 Passkey。尚未登记首个 Passkey 时，重启会生成新码并使旧码失效。
3. 日常使用登录页的“Passkey 登录”，完成系统认证。
4. 添加其他电脑或手机时，在已登录设备的“设置 → 登录与 Passkey → 添加其他设备”生成新授权。

## Android 使用 Google 密码管理工具

### 准备连接和证书

手机与服务器连接同一 Wi-Fi。服务器在项目根目录启用局域网 HTTPS：

```powershell
.\scripts\install-https.ps1
.\scripts\start.ps1 -DevelopmentCapture -LanHttps
```

启动终端会显示 HTTPS 地址、公开 CA 证书路径和证书安装页地址。在手机安装并信任该 CA，再用 Chrome 打开终端提供的 HTTPS 地址。电脑和手机使用同一个域名；手机不能使用服务器电脑的 `localhost` 地址。

完整步骤见[局域网访问与本地 HTTPS](https://github.com/EiraWalker/Linkarium/blob/main/docs/network-access.md)。

### 选择 Google 提供程序并创建 Passkey

1. 在 Android 设置中搜索“通行密钥”或“密码管理”，选择 **Google 密码管理工具（Google Password Manager）** 作为通行密钥服务。菜单名称随系统版本不同。
2. 确保 Google Play 服务正常工作，并能连接 Google 服务；局域网站点也需保持可访问。
3. 在已登录电脑的设置页生成新的设备授权，用手机 Chrome 打开添加链接或扫描二维码。
4. 输入该次授权对应的独立授权码，填写名称，点击“创建 Passkey”。新设备授权五分钟有效，只能成功使用一次。
5. 检查系统窗口显示的保存位置为 **Google Password Manager**，完成保存确认和指纹或系统验证。
6. 网站进入已登录页面后，退出一次，再使用“Passkey 登录”，验证刚创建的凭据可以正常登录。

本次 Google 验收同时确认：服务器新增凭据、登记完成、退出后重新认证成功，且新的登录会话对应刚创建的凭据。原有账号、凭据和收藏数据保留。

## 常见问题

### 网站能打开，但 Google 窗口一直转圈

网站局域网连接与 Google 服务连接是两条不同的网络路径。本次排查曾出现 Google Play 服务 `7: Could not sync consent.`，同时手机连接 Google 服务超时；网络恢复可用后，Google 注册和再次登录均通过。先检查 Google 服务的网络连接，再用新的设备授权重试。

### 小米已经通过指纹，为什么仍登记失败

指纹成功只说明系统身份验证通过，不代表网站已经收到并保存 Passkey。本次小米 FIDO 组件 `220250317` 返回结果存在兼容性问题：Chrome 报缺少 `publicKeyAlgorithm`，Firefox 报缺少 `transports`。当前请使用已验证的 Google 密码管理工具。

网站已修复保存的连接方式提示丢失问题，但这项修复没有解决上述小米响应格式问题。详情见[小米密码管理器排查记录](Android-Passkey-Xiaomi)。

### 更换域名后无法使用原 Passkey

Passkey 与网站域名绑定。创建和登录应使用配置的同一域名；`localhost` 下的凭据不能直接用于局域网 HTTPS 域名。来源配置和凭据恢复见[登录与 Passkey](https://github.com/EiraWalker/Linkarium/blob/main/docs/authentication.md)。
