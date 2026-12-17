# LXServer Mobile

安卓客户端：把你自己部署的 [zues0077/lxserver](https://github.com/zues0077/lxserver) 的 Web 界面装进一个原生 WebView 壳里，手机上直接打开使用（默认端口 `9527`）。

> 为什么是 WebView 壳？lxserver 自带完整的前端（管理控制台 `public/index.html` + Web 播放器 `public/music/`），这套前端本身就是移动端自适应的。直接加载服务器页面，功能最完整（含 WebSocket 同步），体积也最小。应用**不内置前端**，总是直接加载你填写的服务器地址。

## 功能

- 在应用里填写 **服务器地址** 与密码，连接自己的 lxserver。
- **三套密码彼此独立**（别混填）：
  - **用户密码** `userPassword`：普通登录用户的密码，配合「登录用户名」`username` 一起用于 Web 播放器的用户登录页。
  - **管理员密码** `adminPassword`：lxserver 后台设置里的「管理员密码」，用于自动登录管理控制台与播放器的管理员模式，也作为 HTTP Basic 鉴权的密码回退。
  - **播放器访问密码** `playerPassword`：后台设置里的「Web 播放器访问密码」，仅在 lxserver 端开启播放器密码认证后需要。
- **自动登录**（`LxWebViewClient`）：
  - 遇到 HTTP Basic 认证质询时，用「用户名 + 用户密码（为空则管理员密码）」自动应答。
  - 页面加载完成后识别两个登录页并自动填充提交：管理控制台（`#access-password` + `#login-btn`）；播放器登录页（用户登录 tab 用 `#auth-username-input` + `#auth-user-password-input`，播放器模式 tab 用 `#auth-player-password-input`，提交 `#submit-btn`）。只在该表单可见时动作，不会干扰已登录会话。
  - 密码留空则对应表单不自动处理，页面照常手动输入。
- **WebView 细节**：单 WebView 承接 `target=_blank` 新窗口（`onCreateWindow` 复用当前 WebView）；支持缩放/多窗口/自动播放（`mediaPlaybackRequiresUserGesture=false`）；Cookie 与 DOM Storage 开启；进度条与主框架加载错误页；文件下载交给系统下载器；UA 追加 `LXServerMobile/<version>`。
- 局域网 `http://` 明文流量已放开（`network_security_config.xml` 允许 cleartext；信任系统证书，自签 HTTPS 证书不会被信任）。
- 启动异常不会静默崩溃：异常堆栈直接显示在屏幕上并写入日志（`CrashLogger`），便于截图反馈。

## 使用

1. 安装 APK（见「获取 APK」）。
2. 首次启动会自动打开「连接设置」（之后可在右上角菜单进入）。
3. 填写：
   - **服务器地址**：如 `http://192.168.1.100:9527`（不填协议自动补 `http://`）。保存前可用「测试连接」探测 `GET <地址>/health`（8 秒超时）。
   - **登录用户名**、**用户密码**、**管理员密码**、**播放器访问密码**（均按需，见上）。
4. 保存后跳回主界面并按需自动登录。

## 获取 APK

- **Release（推荐）**：[Releases](https://github.com/zues0077/lxserver-mobile/releases)。打 `v*` 标签触发 CI，产物上传为 `lxserver-mobile-<版本>.apk` 并挂到对应 Release；手动触发只把 APK 作为 Actions artifact 保留。
- **签名规则**：仓库 `Settings → Secrets` 配了 `SIGNING_KEY` 时构建**签名的 Release APK**；没配则构建 **Debug APK**（用仓库内固定的 `app/debug.keystore` 签名，连续构建签名一致，可直接覆盖安装）。

## 发布与签名

CI 为 `.github/workflows/build-apk.yml`（打 `v*` tag 或手动 `workflow_dispatch`），需要以下 Secrets 才能产出正式签名包：

| Secret | 说明 |
| --- | --- |
| `SIGNING_KEY` | 签名密钥库 `keystore.jks` 的 **base64** |
| `KEYSTORE_PASSWORD` | 密钥库密码 |
| `KEY_ALIAS` | 密钥别名 |
| `KEY_PASSWORD` | 密钥密码 |

生成并编码密钥库（仅首次）：

```bash
keytool -genkey -v -keystore lxserver-mobile.keystore -alias lxmobile \
  -keyalg RSA -keysize 2048 -validity 10000
base64 -w0 lxserver-mobile.keystore > signing_key.b64
# 把 signing_key.b64 的内容填到 SIGNING_KEY
```

CI 步骤：JDK 17 → Android SDK（platform 34 / build-tools 34.0.0）→ 校验/生成固定 debug keystore → 有 `SIGNING_KEY` 时解码为 `keystore.jks` → 下载 Gradle 8.9（无 wrapper）→ `gradle assembleRelease`（有密钥）或 `assembleDebug` → 上传 artifact → 打 tag 时用 REST API 创建/更新 Release 并上传/替换同名 APK 资产。

## 本地构建

> 需要 Android SDK（API 34）+ JDK 17（项目用 Gradle 8.9，仓库无 wrapper；Android Studio 可直接打开构建）。

```bash
gradle assembleRelease      # 或 Android Studio：Build → Build APK(s)
```

- `applicationId`：`com.zues007.lxservermobile`，`minSdk 26`，`targetSdk 34`，`versionCode 100000`、`versionName 1.0.5`。
- 正式签名通过环境变量注入：`SIGNING_STORE_FILE`、`SIGNING_STORE_PASSWORD`、`SIGNING_KEY_ALIAS`、`SIGNING_KEY_PASSWORD`；缺 `SIGNING_STORE_FILE` 时 release 回退为 debug 签名。
- 已去掉 per-ABI 分包（应用无原生库），单 APK 通用安装且能持续覆盖升级。

## 项目结构

```
app/src/main/
├── java/com/zues007/lxservermobile/
│   ├── MainActivity.kt      WebView 壳、设置加载、错误页、下载、CrashLogger
│   ├── SettingsActivity.kt  连接设置 + 测试连接（/health）
│   ├── LxWebViewClient.kt   Basic 鉴权应答 + 两个登录页的自动填充
│   ├── AppPreferences.kt    SharedPreferences：serverUrl / username / adminPassword / userPassword / playerPassword
│   ├── LxApp.kt             应用入口
│   └── CrashLogger.kt       启动异常落盘
├── res/                     布局（activity_main / activity_settings）、菜单、字符串、主题、图标
└── AndroidManifest.xml
app/build.gradle.kts         版本、固定 debug keystore、release 签名注入
app/debug.keystore           固定 debug 签名（非机密）
.github/workflows/build-apk.yml
```

## 更新日志

见 [CHANGELOG.md](CHANGELOG.md)。

## 许可证

Apache-2.0。Web 界面/播放器来自 [zues0077/lxserver](https://github.com/zues0077/lxserver)（Apache-2.0，上游为 [xcq0607/lxserver](https://github.com/xcq0607/lxserver)），本仓库只做安卓壳封装。
