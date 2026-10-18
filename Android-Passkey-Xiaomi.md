# Android Passkey：小米密码管理器转圈与登记失败

更新日期：2026-10-18。下文保留 08:19 时的排查过程，适用于本次 Android 15、Chrome 155.0.8059.79、小米 FIDO 组件 `com.fido.asm` 版本 `220250317` 的现场。

**当前结论：小米密码管理器未通过注册和登录验收，当前不支持。切换到 Google 密码管理工具后，已在同一手机的 Chrome 中完成注册、退出和再次登录。** 当前支持范围为 Windows 与 Android Chrome ＋ Google 密码管理工具，见[Passkey 支持范围与使用指南](Passkey-Compatibility)。

网站侧的连接方式提示修复已部署并推送，提交为 [`39de0c7`](https://github.com/EiraWalker/Linkarium/commit/39de0c77c1fdac3737a342867cd77c9db583c493)。修复后，小米端完成指纹和本地创建，Chrome 仍报缺少 `publicKeyAlgorithm`，Firefox 报缺少 `transports`；返回结果未交回网页，网站未完成登记。该响应格式问题仍未解决。

## 现象与定位

手机打开局域网 HTTPS 的设备登记链接，输入授权码并创建 Passkey 后，网页显示“正在登记”，Android 底部系统面板持续转圈。

本次观察到：

- 网站会话接口与 `/api/v1/session/passkey/register/options` 均返回 HTTP 200，注册参数接口耗时约 28 ms。
- 服务端注册 challenge 保持 `pending`，没有收到创建结果。
- 前台系统窗口属于 `com.google.android.gms/.auth.api.credentials.fido.registration.ui.RegistrationActivity`，进度条属于 Google Play 服务。
- Google Play 服务日志出现 `7: Could not sync consent.`；手机连接 Google 账号、API、密码管理器服务器的 TCP 测试均超时。Google 的通用状态码中，`7` 表示网络错误。[状态码说明](https://developers.google.com/android/reference/com/google/android/gms/common/api/CommonStatusCodes)

据此确认，最初的转圈发生在 Google 提供程序的创建流程中。网站成功返回注册参数，并不代表系统提供程序已经创建凭据。

用户原本已将小米设为首选，但系统的**启用提供程序列表**仍包含 Google。网站使用标准 WebAuthn，没有指定 Google 为保存位置。Android 的提供程序选择应在手机系统层处理。[Android 支持说明](https://developers.google.com/identity/passkeys/supported-environments)

## 本次怎样切换到小米

### 先检查实际配置

手机通过 USB 连接并允许调试后，在 PowerShell 中查询。`$deviceSerial` 使用 `adb devices` 显示的目标手机序列号；连接了模拟器或其他手机时，也应明确指定目标。

```powershell
$deviceSerial = '<目标手机序列号>'
adb -s $deviceSerial shell settings get secure credential_service
adb -s $deviceSerial shell settings get secure credential_service_primary
```

两项设置分别控制：

| 设置项 | 含义 |
| --- | --- |
| `credential_service` | 已启用的凭据提供程序 |
| `credential_service_primary` | 首选凭据提供程序 |

本次原始配置为：

| 设置项 | 观察结果 |
| --- | --- |
| 已启用列表 | Google、小米 `com.miui.contentcatcher` 服务，以及 `com.miui.passwords` 服务名称 |
| 首选列表 | 两个小米服务名称 |
| 实际安装情况 | 存在 `com.miui.contentcatcher`，未安装 `com.miui.passwords` |

“首选已是小米”和“实际登记进入 Google”在此次现场同时成立。不要仅凭首选设置的文字判断实际使用了哪个提供程序。

### 备份再修改

优先通过手机设置搜索“通行密钥”或“密码管理”，选择实际可用的小米服务。为隔离此次问题，本次将启用列表与首选列表都统一为一个已经核实存在的小米服务。

以下是本次 ADB 操作的等效命令。**这是整台手机的 Credential Manager 配置，会影响其他应用的凭据提供程序选择；应先备份。组件名称与系统版本有关，先核对安装情况，不能直接套用到所有小米手机。**

```powershell
# 保存原始值；备份文件保存在电脑本地。
$providerBackup = @{
    credential_service = (adb -s $deviceSerial shell settings get secure credential_service).Trim()
    credential_service_primary = (adb -s $deviceSerial shell settings get secure credential_service_primary).Trim()
}
$providerBackup | ConvertTo-Json | Set-Content -Encoding utf8 .\passkey-provider-backup.json

# 本次手机核实存在的包。
adb -s $deviceSerial shell pm path com.miui.contentcatcher

$xiaomiProvider = 'com.miui.contentcatcher/com.miui.credential.provider.XiaomiCredentialProviderService'
adb -s $deviceSerial shell settings put secure credential_service_primary $xiaomiProvider
adb -s $deviceSerial shell settings put secure credential_service $xiaomiProvider

# 回读两项值，确认修改实际生效。
adb -s $deviceSerial shell settings get secure credential_service
adb -s $deviceSerial shell settings get secure credential_service_primary
```

本次操作移除了 Google 作为启用凭据提供程序的选项，保留 Google Play 服务、Google 账号及已有 Passkey。配置中不存在的服务名称也被移除；没有卸载任何应用。

如需恢复，以原备份内容为准：

```powershell
$providerBackup = Get-Content -Raw .\passkey-provider-backup.json | ConvertFrom-Json
adb -s $deviceSerial shell settings put secure credential_service_primary "$($providerBackup.credential_service_primary)"
adb -s $deviceSerial shell settings put secure credential_service "$($providerBackup.credential_service)"
```

如果原始值为 `null`，表示该项原先没有显式值，应使用 `settings delete secure <设置项>` 恢复未设置状态，而不是写入字符串 `null`。

### 验证提供程序确实变了

重新生成设备授权，打开新登记链接并提交。在本次手机上，系统确认框的保存位置从 **Google Password Manager** 变为小米服务显示的 **Manage passwords**，随后出现小米的指纹流程。

进一步的日志显示小米指纹验证成功，证明实际进入了小米提供程序。仍需继续检查注册结果是否到达服务端。授权码有效期为五分钟，单次 WebAuthn challenge 也有独立期限；诊断拖延至过期时，应重新生成授权，避免把过期错误当成提供程序故障。

小米官方也说明其通行密钥管理器实现标准 Credential Manager 接口；使用同一标准接口即可接入，不需要让网站绑定 Google 账号。[小米开发指南](https://dev.mi.com/xiaomihyperos/documentation/detail?pId=1939)

## 切换后发现的第二个问题：连接方式元数据丢失

切换到小米后，原先的 Google 转圈被绕开，但本次登记仍失败：

1. 小米日志记录 `onAuthenticationSucceeded`，指纹验证成功。
2. 随后小米 FIDO 组件抛出 `NullPointerException`，调用目标为 `java.lang.String c3.e.g()`。
3. 浏览器显示 `An unknown error occurred while talking to the credential manager.`；服务端没有完成登记。

对本机系统 APK 的只读分析显示：该版本小米组件将已知 transport 字符串映射为枚举；遇到未知字符串返回 `null`，后续序列化时直接调用枚举方法，可能触发上述空指针。现场组件支持的名称包括 `usb`、`nfc`、`ble`、`internal`、`hybrid`。

同时确认 Linkarium 已保存现有凭据的 `transports`，本次现有凭据记录为 `internal`，但生成注册和登录参数时只带回了凭据 ID，遗漏了这些已知的连接方式。

**证据边界：未知 transport 触发空指针的代码路径已定位；未直接抓取 Chrome 到系统提供程序边界的完整请求，不能将某个具体未知值认定为本次现场已捕获的输入。** Chromium 同版本源码中也有过滤 `smart-card` transport 以避免兼容问题的逻辑，但这本身不能替代小米真机复验。[Chromium 155 源码](https://chromium.googlesource.com/chromium/src/+/155.0.8059.79/components/webauthn/android/java/src/org/chromium/components/webauthn/Fido2Api.java)

### 网站侧修复方法

在后端生成凭据描述符时，带回数据库中已知的真实连接方式，供注册的 `excludeCredentials` 和登录的 `allowCredentials` 共同使用：

```python
PublicKeyCredentialDescriptor(
    id=base64url_to_bytes(item.credential_id),
    transports=[AuthenticatorTransport(value) for value in item.transports] or None,
)
```

该修复位于 `backend/runtime/authentication.py` 的 `_options`。它保留实际记录，不硬编码小米设备判断；缺少连接方式记录的旧凭据仍保持“未知”，不伪造为 `internal`。

08:19 时，本地工作树已实现上述修复，并新增 `test_saved_transports_are_retained_in_registration_and_login_options`，检查 `internal`、`usb/nfc`、`internal/hybrid` 和空记录在注册、登录参数中的处理。当时相关测试日志显示 **35 项测试通过**。

后续修复已发布，后端验证共运行 223 项测试，220 项通过、3 项平台相关跳过。小米真机复验仍遇到前述响应格式错误，**不能据此宣称小米创建和登录已经通过**。

## 完整验收条件

- 新登记流程进入小米提供程序，而不是 Google 注册窗口。
- 完成手机本人的指纹或系统身份验证。
- 注册结果成功提交给网站，服务端新增对应凭据，challenge 变为 `completed`，手机进入已登录状态。
- 退出后，再用刚创建的小米 Passkey 成功登录。
- 既有凭据、账号和收藏数据保持可用。

配置回读成功、出现小米确认框、指纹成功、自动化测试通过，分别只证明对应环节；完整验收需要上述流程全部成立。

公开排查资料只保留脱敏的错误与状态。授权码、登记链接的 token、Cookie、账号标识、手机序列号及原始认证数据不应发布到 Wiki。
