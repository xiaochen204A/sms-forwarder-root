# 短信转发（Root 版）Android

收到短信后自动转发，支持三种方式（可同时开）：

1. **短信转发**：转发到另一个手机号（格式：发件人 + 时间 + 内容）
2. **邮件转发**：通过 SMTP 发到邮箱（QQ/163 用授权码，服务器留空自动猜，端口 465/587）
3. **Webhook 转发**：HTTP POST JSON 到你填的地址，可接自己的服务器、Bark、Telegram Bot 中转等
   ```json
   {"sender":"10086","body":"验证码123456","time":"2026-12-27 00:20:00","text":"【短信转发】\n来自: 10086\n..."}
   ```

## 界面预览

| 主页 | 设置 |
|---|---|
| ![主页](screenshots/home.jpg) | ![设置](screenshots/settings.jpg) |

## 系统要求

- 最低 Android 8.0（API 26）
- 普通广播转发：Android 8.0 以上均可
- LSPosed 模块模式：需 LSPosed（新版走现代 libxposed API 101/102，老版走兼容入口），已在 Android 17 + 澎湃 OS 4 实测可用
- Root 一键授权：Magisk / KernelSU / APatch 任一；没有 Root 也能用普通权限模式

## Root 用途

点界面里的「申请 Root 并一键授权」，App 会通过 `su`（兼容 Magisk / KernelSU / APatch）：

- 一键授予接收/读取/发送短信、通知权限，不用逐个点系统弹窗
- 放行 AppOps，避免国产 ROM 拦截短信广播/后台运行
- 加入电池优化白名单（`dumpsys deviceidle whitelist`），防杀后台

没有 Root 也能用：点「申请普通权限」+「忽略电池优化（手动）」即可。

## 其他功能

- 前台保活服务（常驻通知）+ 开机自启，防被系统回收
- 双卡过滤：只转发卡一 / 卡二 / 两张卡一起
- 双目标号码：短信可同时转发到两个手机号
- 关键词过滤：多个关键词逗号隔开，命中任意一个转发，留空 = 全部转发
- 免打扰时间段：按星期和时间暂停转发，支持跨夜
- 主页/设置双页 + 转发二级菜单，底部液态玻璃栏（可拖动），返回手势与动画
- 自定义背景、跟随系统深浅色与系统动态取色
- 内置使用教程（含澎湃 OS 注意事项），首次打开有免责声明
- 长短信自动合并；60 秒内重复短信去重；发件人=目标号码时不短信转发，防回环
- Webhook 失败自动重试 3 次
- 界面内查看转发日志

## 使用步骤

1. 安装 `sms-forwarder-root.apk`（需允许安装未知来源应用）
2. 打开 App，填目标手机号和/或 Webhook 地址，勾选转发方式
3. 点「申请 Root 并一键授权」，在 Magisk/KernelSU 弹窗里允许
4. 打开「开启转发」开关，点「保存设置」
5. 点「发送测试转发」验证，再发一条真短信到这台手机确认
6. 建议在系统设置里把本 App 设为「允许自启动 / 后台无限制」（国产 ROM 尤其重要）

注意：短信转发会产生短信费用（按运营商套餐）；转发内容含验证码等敏感信息，Webhook 地址请用 HTTPS 且不要填不可信的地址。

## 构建

方式一（已验证，免 Gradle）：

```bash
# 准备 JDK 17 + Android SDK platform-34 / build-tools 34 后
JAVA_HOME=/path/to/jdk ANDROID_SDK=/path/to/android-sdk ./build.sh
# 产物：sms-forwarder-root.apk（debug 签名）
```

方式二：用 Android Studio 打开本目录（已带 Gradle 配置），直接 Run / Build APK。

- 包名：`com.pexel.smsforwarder`
- minSdk 26（Android 8.0）/ targetSdk 34
- 纯 Java + 系统 API，无第三方依赖

## 代码结构

| 文件 | 作用 |
|---|---|
| `MainActivity.java` | 设置界面 |
| `SmsReceiver.java` | 接收短信广播，合并长短信 |
| `Forwarder.java` | 转发核心：短信 + Webhook、过滤、去重、防回环 |
| `RootHelper.java` | su 执行、一键授权、电池白名单 |
| `KeepAliveService.java` | 前台保活服务 |
| `BootReceiver.java` | 开机自启 |
| `Prefs.java` / `LogStore.java` | 配置与日志 |

## 更新记录

- v1.1：修复 Android 12+ 长短信转发失败 `getGroupIdLevel1`（`divideMessage` 需 READ_PHONE_STATE），改为自研分段 + 补授该权限；双卡用默认短信卡发送；日志新增实际发送结果。
- v2.0：新增 LSPosed 模块模式。Hook 电话存储（com.android.providers.telephony）的 SmsProvider.insert，短信入库即转发，不依赖广播权限/保活。界面可切换 LSP / 普通广播 / 两者，默认 LSP。LSPosed 中启用模块、作用域勾选「电话存储」后重启生效，界面会显示模块是否已激活。
- v2.1：修复 LSP 模式无日志/不转发。Hook 改为把短信广播回 App 进程转发（配置/日志/去重统一，避免 Hook 进程读不到设置静默失败）；兼容 insert 三参签名与 bulkInsert；LSP 未激活时自动临时用广播转发并在日志提示；新增一键诊断按钮。
- v2.2：迁移到现代 libxposed API（101/102），保留旧版兼容入口。已在 Android 17 + 澎湃 OS 4 实测可用。
- v2.3：深色卡片 UI。
- v2.4：主页/设置双页 + 液态玻璃滑动底栏，顶部模块激活横幅，首次打开选择 Root / 免 Root。
- v2.5：新增邮件转发（SMTP，支持 465 SSL / 587 STARTTLS，失败自动重试）。
- v2.5.6：三页滑动（主页/转发/设置）、自定义背景、SIM 卡一/卡二过滤、双目标号码、免打扰时间段（可选星期）。注：液态玻璃底栏计划移除，待定。

- v2.6.9：主页/设置双页（转发为二级菜单）、底部液态玻璃栏（可拖动）、返回手势与动画、首次打开免责声明、使用教程（含澎湃 OS 注意事项）、自定义背景、SIM 卡一/卡二过滤、双目标号码、免打扰时间段（可选星期）、邮件转发。

## 免责声明

本软件为免费软件，禁止商业倒卖、私自贩卖或以任何形式收费分发。

本软件仅供个人学习与自用，短信转发涉及您的隐私信息，请自行妥善保管目标号码、邮箱授权码等配置。因使用本软件造成的任何损失（包括但不限于短信费用、信息泄露、账号异常），由使用者自行承担，作者不承担任何责任。

本软件申请 Root 权限仅用于保活，防止被系统杀后台导致转发中断，不会用于其他用途。如您对 Root 授权的安全性有顾虑，请勿启用 root，或自行卸载删除。

下载或使用本软件即表示您已阅读并同意以上声明。
