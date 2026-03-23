# 方程脉搏 / Formula Pulse 隐私权政策

生效日期：2026 年 3 月 23 日

重要提示：
本文档已根据当前项目代码中的实际功能编写，适用于应用 `方程脉搏 / Formula Pulse` 当前版本。发布到应用商店前，请将文中的开发者联系方式替换为您实际对外公开的联系邮箱或联系页面。

建议替换项：
- 开发者联系邮箱：`lipeizeamm@163.com`

## 1. 我们是谁

`方程脉搏 / Formula Pulse` 是一款用于展示 Formula 1 公开赛事数据的 Android 应用。本应用主要通过公开数据源为用户提供赛历、积分榜、赛事数据、天气信息、圈速与遥测等可视化内容。

## 2. 本政策适用范围

本隐私权政策适用于您通过 Android 设备使用 `方程脉搏 / Formula Pulse` 时，与本应用相关的数据处理活动。

本政策不适用于第三方网站、第三方接口或第三方服务自身的数据处理行为。例如，当本应用请求公开赛事数据时，相关第三方服务可能会基于其自身规则处理网络请求信息。

## 3. 我们收集哪些信息

根据当前版本的代码实现，本应用：

- 不要求您注册账号。
- 不要求您登录。
- 不收集您的姓名、手机号、电子邮箱、身份证号等个人身份信息。
- 不读取您的通讯录、相册、短信、麦克风、摄像头或精确位置。
- 不请求蓝牙、通话记录、日历等敏感权限。

当前版本中，本应用仅涉及以下与使用相关的数据处理：

### 3.1 设备本地设置数据

为了保存您的使用偏好，本应用会在您的设备本地保存以下设置：

- 应用语言设置，例如中文或英文。
- 应用主题设置，例如深色模式或浅色模式。

这些设置仅保存在您的设备本地，用于在您下次打开应用时恢复相应界面偏好。

### 3.2 网络访问相关信息

本应用当前申请的权限仅为：

- `android.permission.INTERNET`

该权限仅用于从公开数据源获取 F1 赛事相关数据与资源，例如赛程、车手、天气、位置、圈速、遥测和历史数据文件等。

在您使用本应用访问在线数据时，相关网络服务提供方可能会接收常规网络请求信息，例如：

- 您的 IP 地址
- 请求时间
- 设备与网络的基础技术信息
- 您访问的接口路径或资源地址

此类信息通常由对应第三方服务在其服务器侧自动记录，不属于本应用在设备端主动采集的额外个人信息。

## 4. 我们如何使用这些信息

我们处理上述信息的目的仅限于：

- 为您展示 F1 赛事数据、天气数据和历史数据内容。
- 保存您的语言与主题偏好。
- 改善应用界面的一致性与使用体验。
- 保持应用正常联网和数据加载功能。

我们不会将您的本地设置数据出售给任何第三方。

## 5. 数据来源与第三方服务

根据当前版本代码，本应用主要使用以下公开数据来源：

- OpenF1 API：`https://api.openf1.org/`
- GitHub 历史数据资源：`https://github.com/lpz7777777/F1_Historical_Data`
- GitHub Raw 内容分发地址：用于读取公开历史数据文件

这些第三方服务在您使用本应用时，可能因网络请求而处理必要的技术信息。关于第三方服务如何处理信息，请以其各自隐私政策、服务条款或相关公开说明为准。

## 6. 本地存储与数据保留

根据当前版本代码，本应用会在设备本地使用系统提供的 `SharedPreferences` 保存您的以下设置：

- 语言设置
- 主题设置

这些数据：

- 仅保存在您的设备本地；
- 不会自动上传到开发者服务器；
- 会在您卸载应用后随应用本地数据一并删除，除非设备系统另有缓存机制。

## 7. 我们不会做的事情

根据当前版本代码，本应用当前没有接入以下功能：

- 广告 SDK
- 用户行为统计 SDK
- 崩溃分析 SDK
- 用户注册与登录系统
- 应用内支付
- 个性化广告推荐

如果未来版本接入上述能力，或新增对敏感信息的处理，我们会在更新版本前同步修订本隐私权政策，并在必要时以适当方式向您说明。

## 8. 儿童个人信息保护

本应用面向 Formula 1 数据与赛事信息浏览场景设计，当前版本不以主动收集儿童个人信息为目的。

如果您的商品详情面向未满 13 周岁的儿童，建议您同时确保：

- 商品详情页明确披露本隐私权政策；
- 应用实际功能与“用户数据”申报内容保持一致；
- 未引入与儿童保护要求冲突的第三方 SDK 或数据收集行为。

如果您认为儿童在未经监护人同意的情况下向本应用提供了个人信息，请通过下方联系方式与开发者联系，我们将在核实后尽快处理。

## 9. 数据安全

我们会尽合理努力，采取适当措施保护应用中的本地设置数据与正常网络传输过程中的信息安全。

但请您理解：

- 任何互联网传输方式都无法保证百分之百安全；
- 第三方服务的可用性与安全性不完全由本应用控制；
- 您设备本身的安全设置也会影响数据保护效果。

## 10. 您的权利与选择

您可以随时通过以下方式管理与控制数据：

- 在应用设置页面切换语言或主题；
- 通过卸载应用删除本地保存的设置数据；
- 在设备系统层面管理网络访问权限或联网环境。

如果您对本隐私权政策或相关数据处理有疑问，也可以通过开发者联系方式与我们联系。

## 11. 隐私权政策的更新

我们可能根据应用功能变更、法律法规要求或运营需要对本隐私权政策进行更新。

更新后的版本将通过以下一种或多种方式向您提供：

- 更新本页面内容；
- 在应用发布页面或代码仓库中更新文档；
- 在必要时通过应用内说明提示重要变化。

如无特别说明，更新后的隐私权政策自公布之日起生效。

## 12. 联系我们

如果您对本隐私权政策有任何疑问、意见或请求，请通过以下方式联系开发者：

- 电子邮箱：`lipeizeamm@163.com`

---

# Privacy Policy for Formula Pulse

Effective Date: March 23, 2026

Important Notice:
This document is written based on the current codebase behavior of `Formula Pulse / 方程脉搏`. Before publishing this policy in an app store listing, please replace the placeholder contact information with your actual public contact email or support page.

Recommended placeholders to replace:
- Developer contact email: `lipeizeamm@163.com`

## 1. Who We Are

`Formula Pulse / 方程脉搏` is an Android application that displays publicly available Formula 1 data. The app provides race schedules, standings, race data, weather data, lap information, telemetry, and related visualizations through public data sources.

## 2. Scope of This Policy

This Privacy Policy applies to your use of `Formula Pulse / 方程脉搏` on Android devices.

This policy does not apply to third-party websites, APIs, or services themselves. When the app requests public race data, those third-party services may process network request information under their own rules.

## 3. Information We Collect

Based on the current implementation, this app:

- Does not require account registration.
- Does not require login.
- Does not collect your name, phone number, email address, ID number, or similar personal identity information.
- Does not access your contacts, photos, SMS, microphone, camera, or precise location.
- Does not request sensitive permissions such as Bluetooth, call logs, or calendar access.

The current version only involves the following data processing:

### 3.1 Local Device Preference Data

To preserve your preferences, the app stores the following settings locally on your device:

- App language preference, such as Chinese or English
- App theme preference, such as dark mode or light mode

These settings are stored only on your device and are used to restore your UI preferences when you reopen the app.

### 3.2 Network Access Information

The app currently declares only one permission:

- `android.permission.INTERNET`

This permission is used only to retrieve publicly available F1-related data and resources, such as schedules, drivers, weather, positions, laps, telemetry, and historical data files.

When you use the app to access online data, third-party service providers may receive standard network request information, such as:

- Your IP address
- Request time
- Basic device and network technical information
- The API path or resource URL requested

Such information is commonly processed automatically by the relevant third-party services on their own servers, and is not additional personal information actively collected by the app on your device.

## 4. How We Use Information

We use the above information only to:

- Display F1 race, weather, and historical data to you
- Save your language and theme preferences
- Improve UI consistency and usability
- Keep normal networking and data loading functions working

We do not sell your local preference data to third parties.

## 5. Data Sources and Third-Party Services

Based on the current codebase, the app primarily uses the following public data sources:

- OpenF1 API: `https://api.openf1.org/`
- GitHub historical data repository: `https://github.com/lpz7777777/F1_Historical_Data`
- GitHub Raw content delivery endpoints for public historical data files

These third-party services may process necessary technical information because your device sends requests to them. Please refer to their own privacy policies, terms, or public documentation for details about their data practices.

## 6. Local Storage and Data Retention

Based on the current implementation, the app uses Android `SharedPreferences` to store:

- Language settings
- Theme settings

This data:

- Is stored only on your device
- Is not automatically uploaded to a developer-controlled server
- Will normally be removed when you uninstall the app, subject to system-level caching behavior

## 7. What We Do Not Currently Use

Based on the current version of the app, it does not currently include:

- Advertising SDKs
- Analytics SDKs
- Crash reporting SDKs
- User registration or login systems
- In-app payments
- Personalized advertising

If future versions add any of the above features, or begin handling additional sensitive information, this Privacy Policy will be updated accordingly before or together with such changes.

## 8. Children's Privacy

The app is designed for Formula 1 data and race information browsing, and the current version is not intended to actively collect personal information from children.

If your store listing is directed to children under 13, you should also ensure that:

- This Privacy Policy is clearly disclosed in the store listing
- Your Data safety / user data declarations match the app's actual behavior
- No third-party SDKs or collection practices conflict with child protection requirements

If you believe a child has provided personal information without guardian consent, please contact the developer using the details below, and we will review and handle the request as appropriate.

## 9. Data Security

We take reasonable measures to protect locally stored preference data and support secure normal network transmission.

However, please understand that:

- No internet transmission method can be guaranteed 100% secure
- The availability and security of third-party services are not fully controlled by this app
- The security of your device also affects data protection outcomes

## 10. Your Choices

You may manage your data and preferences at any time by:

- Changing language or theme in the app settings
- Uninstalling the app to remove locally stored preference data
- Managing network access through your device or system settings

If you have questions about this Privacy Policy or related data handling, you may also contact the developer.

## 11. Changes to This Privacy Policy

We may update this Privacy Policy based on app feature changes, legal requirements, or operational needs.

Updated versions may be provided through one or more of the following:

- Updating this page
- Updating the document in the app listing or code repository
- Showing an in-app notice where necessary for important changes

Unless otherwise stated, the updated Privacy Policy becomes effective on the date it is posted.

## 12. Contact Us

If you have any questions, comments, or requests regarding this Privacy Policy, please contact the developer:

- Email: `lipeizeamm@163.com`
