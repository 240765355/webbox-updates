# 网页盒子 WebBox

**把任何网站变成一个真正的安卓应用，安装到桌面上。**

网页盒子是一款安卓工具：输入网址，它会在手机本地把这个网站打包成一个独立应用，经系统安装框确认后真安装到桌面——不是浏览器快捷方式，而是一个有自己图标、自己登录数据、可以单独卸载的应用。

当前版本：**1.1** · 需要 Android 10 及以上 · 安装包约 0.9 MB

## 下载安装

**[⬇️ 点击下载最新版 webbox.apk](https://raw.githubusercontent.com/240765355/webbox-updates/main/webbox.apk)**

下载后点开安装（手机提示未知来源时允许本次安装即可）。装好后打开网页盒子，第一次创建应用时会提示允许「安装未知应用」，开一次就行。

之后不用再手动下载：应用每天自动检查一次新版，也可以在「检查更新」页点「立即检查」，有新版点一下即可下载安装。

## 它能做什么

### 网站变应用
- 输入网址即可生成独立应用，真安装到桌面，图标和名称都可自定义
- 支持带端口、路径、参数的完整网址
- 同一个网站可以复制多份，每份登一个不同账号，互不干扰

### 登录记忆
- 登录一次后关掉后台再打开，不用重新登录
- 账号密码加密保存在手机本地，不上传任何服务器
- 登录过期时经指纹/锁屏确认后自动填充，不用手输
- 每个应用登录数据完全隔离

### 图标编辑
- 自动抓取网站图标，也可以换成自己的图片
- 图标背景颜色、大小、形状（圆形/圆角方形）可调
- 背景去除和颜色叠加，实时预览，装到桌面就是你调的样子

### 应用内菜单
前进、复制链接、在浏览器打开、主页、刷新、分享、页面内查找、阅读视图、文字缩放、网站权限（摄像头/麦克风/定位）、标题栏、全屏、下拉刷新、桌面版网站，一应俱全。

### 分类设置
行为、外观、视频和声音（后台播放、悬浮窗）、通知、隐私和权限（应用锁）、链接处理、用户脚本、高级（自定义 UA）等分类设置，每个应用可单独配置。

### 广告拦截
- 内置多套拦截列表预设（推荐/轻度/激进/极致），可搜索勾选
- 按域名拦截广告和跟踪器，EasyList 规则隐藏广告空框
- 某个网站被误拦时，可在该应用内单独关闭

### 备份与恢复
应用列表、设置、图标和签名钥匙可导出为密码加密的备份文件，换手机恢复后继续用。

### 主题与语言
浅色/深色/跟随系统主题；界面支持 20 种语言，默认跟随系统语言，网站语言随之切换。

### 联网更新
打开应用自动检查新版，弹窗显示更新说明，点击即可下载、校验并安装；也可以在更新页手动「立即检查」。

## 使用方法

1. 打开网页盒子，点「+ 添加应用」
2. 输入名称和网址（或粘贴完整网址自动识别）
3. 点创建，在系统安装框里确认安装
4. 桌面上就多了一个独立应用，打开登录一次，之后免登录使用

## 常见问题

**和浏览器「添加到主屏幕」有什么区别？**
快捷方式只是打开浏览器；网页盒子生成的是真应用，有独立图标、独立登录数据、独立设置，可以像普通应用一样卸载和更新。

**账号密码安全吗？**
只加密保存在你的手机本地，不上传。自动填充前需要指纹或锁屏确认。

**为什么安装时要开「安装未知应用」权限？**
因为生成的新应用要通过系统安装框安装，这是安卓的规定，开一次即可；每次安装仍需你点确认。

**更新后登录数据会丢吗？**
不会。覆盖升级保留全部应用和登录数据，不要先卸载旧版。

**网站通知能收到吗？**
页面打开期间的网站通知可以；网页推送（Web Push）在 WebView 中无法实现，关掉应用后收不到推送。

## 更新日志

### 1.1
修复部分应用安装包无效无法安装的问题；带端口的网址地址显示完整，安装失败会提示具体原因。

### 1.0
正式版发布：联网更新上线，打开应用自动检查新版，点击即可下载安装；关于页新增完整功能介绍。

---

# WebBox (English)

**Turn any website into a real Android app on your home screen.**

WebBox packages a website into a standalone app locally on your phone and installs it through the system installer — not a browser shortcut, but a real app with its own icon, its own login data, and its own settings.

Current version: **1.1** · Android 10+ · ~0.9 MB

**[⬇️ Download the latest webbox.apk](https://raw.githubusercontent.com/240765355/webbox-updates/main/webbox.apk)**

Highlights: true standalone installs, stay-signed-in with encrypted on-device credential storage and biometric autofill, multiple copies for multiple accounts, icon editor, in-app menu (find in page, reader view, text zoom, site permissions, desktop site), categorized settings, ad & tracker blocking with curated lists, encrypted backup/restore, light/dark themes, 20 interface languages following your system language, and built-in online updates.

## Changelog

### 1.1
Fixes some apps failing to install with an invalid package error; URLs with a port now display in full, and install failures show the specific reason.

### 1.0
First stable release: online updates are live — the app checks for a new version on open and you can download and install it with a tap; the About page now includes a full feature guide.
