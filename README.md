<p>
<picture>
  <source media="(max-width: 760px) and (prefers-color-scheme: dark)" srcset="assets/portfolio/hello-mobile-dark.svg">
  <source media="(max-width: 760px)" srcset="assets/portfolio/hello-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/portfolio/hello-dark.svg">
  <img src="assets/portfolio/hello-light.svg" width="100%" alt="你好，我是 Builder，移动端开发工程师。主要使用 Android、iOS、Flutter、Rust 和 Tauri。">
</picture>
</p>

我做 Android 和 iOS 应用，也用 Flutter 和 Rust 开发跨平台工具。在生鲜市场的开单项目里，我让手机直接读取电子秤的重量，开完单就能打印小票。

## <img src="assets/portfolio/star.svg" width="21" alt=""> 精选项目

<a href="https://github.com/Builder0615/money-income-release"><img align="right" width="21%" src="assets/portfolio/money-income.svg" alt="来财分析 Amazon 运营报表"></a>

### [来财 Amazon Agent](https://github.com/Builder0615/money-income-release) · 运营分析

导入 Amazon 的订单、库存或广告报表，找出异常。来财会在分析草稿里列出判断依据和需要复核的问题。

`Electron` `React` `TypeScript`　 [下载 Mac 版 ↗](https://github.com/Builder0615/money-income-release/releases/latest)

<details>
<summary>从一份报表开始</summary>

1. 在搭载 Apple 芯片的 Mac 上安装来财，在设置中添加模型服务商并选择文本模型。
2. 将一份 CSV 报表导入资料中心，按站点和周期保存快照。店铺数据由你手动导入。
3. 在工作台询问「哪些商品的库存需要优先复核？」，再对照原表检查依据。使用云端模型时，所选资料会发送给你配置的服务商。

</details>

---

<img align="right" width="21%" src="assets/portfolio/AI-Pin.svg" alt="AI DOU 拼豆图纸与镊子">

### AI DOU · 拼豆助手

把照片转成拼豆图纸，按手里的拼豆品牌匹配色号。动手前可以逐格修图，查看每种颜色要用多少颗。

`Android` `Kotlin` `Jetpack Compose`

<details>
<summary>从照片到第一张拼豆图纸</summary>

1. 在「创作」里选好品牌色盘，从相册导入一张图片，设定图纸尺寸和颜色数量。
2. 放大画布，打开坐标和色号，用吸色、画笔和填充工具调整细节。
3. 保存作品，在「我的作品」里导出带色号的图纸，在「我的色系」里核对用量和库存。

</details>

---

<a href="https://photo-guide-poses.pages.dev/"><img align="right" width="21%" src="assets/portfolio/photo_guide.svg" alt="Pose Guide 取景框中的姿势轮廓"></a>

### [Pose Guide](https://photo-guide-poses.pages.dev/) · 姿势指南

从 1,344 个姿势中选一个，把示范轮廓叠在取景框上，照着调整站位和手脚位置。拍完可以打开示范对比动作。

`Kotlin` `Swift` `CameraX` `Vision`　 [浏览姿势库 ↗](https://photo-guide-poses.pages.dev/)

<details>
<summary>试拍「活力侧步」</summary>

在应用里搜索编号 **364**，点「开始对照拍摄」。点快门旁的缩略图，拖动、缩放示范图，把透明度调到 0% 就只剩绿色轮廓。保存的照片里不会出现示范、网格或提示。

</details>

---

<a href="https://github.com/Builder0615/cat-download/tree/main/android"><img align="right" width="21%" src="assets/portfolio/cat-download.svg" alt="小黑下载的黑猫与媒体播放器"></a>

### [小黑下载](https://github.com/Builder0615/cat-download/tree/main/android) · Cat Download

基于 OmniGet（现 [LibreGet](https://github.com/OpenSelena/libreget)）二次开发的 Android 客户端。在手机上解析链接、预览视频，再选清晰度或只保存音频。

`Kotlin` `Jetpack Compose` `FFmpeg`　 [下载 Android 版 ↗](https://github.com/Builder0615/cat-download/releases/latest)

<details>
<summary>从链接到本地文件</summary>

在 Android 8.0 及以上设备上安装 APK，粘贴有权下载的媒体链接。首页的黑猫会随解析进度变换动作。预览后点「下载」选择格式，在下载页可以暂停、继续、重试或分享文件。

</details>

---

<a href="https://github.com/Builder0615/my-style"><img align="right" width="21%" src="assets/portfolio/my-style.svg" alt="My Style 虚拟试穿"></a>

### [My Style](https://github.com/Builder0615/my-style) · AI 试穿

接入自己的图像服务，用照片试穿衣服并导出海报。也可以在「灵感」页同时生成三套搭配。

`Flutter` `Dart`　 [下载 Android 版 ↗](https://github.com/Builder0615/my-style/releases/latest)

<details>
<summary>第一次试穿</summary>

1. 从发布页下载 APK，在「设置 → AI 支持」中配置图片生成模型。
2. 选择一张人像，按需添加服装、姿势或文字描述。点击生成后，所选内容会发送到你配置的服务商。
3. 在退出应用前，把喜欢的结果保存到相册。应用内不保留生成历史。

</details>

## <img src="assets/portfolio/star.svg" width="21" alt=""> 移动端实践

我参与开发的两款 Android 应用在 Google Play 合计下载超过 **100 万次**。

<details>
<summary>查看应用与上架记录</summary>

- **F1 Rockets VPN**　[Android 版 · Uptodown](https://f1-rockets-vpn-fast-and-private.en.uptodown.com/android) · [PRO 版上架记录 · Chrome-Stats](https://chrome-stats.com/d/com.netspeedup.jerry)
- **Hyena VPN**　[App Store](https://apps.apple.com/us/app/hyena-vpn-secure-fast/id6474533448)（需使用非国区 Apple 账号查看）
- **Asita 智能健身**　[应用宝](https://sj.qq.com/appdetail/net.asita.asita_x.asita_x) · [小米应用商店](https://app.mi.com/details?id=net.asita.asita_x.asita_x) · [App Store](https://apps.apple.com/cn/app/asita/id1642441886) · [Google Play](https://play.google.com/store/apps/details?id=net.asita.asita_x.asita_x)

</details>

- **稳定性**　追查应用退出时的卡顿，修复 ZeroMQ 断连阻塞主线程导致的 ANR，以及并发释放资源时的崩溃。
- **跨端组件**　用 Jetpack Compose 和 SwiftUI 实现同一套反馈流程，支持附上截图、视频和日志。
- **硬件接入**　为热敏打印机处理图片，用大津法和双峰均值法选取灰度阈值，让黑白小票上的图案更清晰。

**联系我**　[个人主页 ↗](https://site.builder.work.gd/)　·　[1206632173@qq.com](mailto:1206632173@qq.com)

[浏览全部公开仓库 →](https://github.com/Builder0615?tab=repositories)　·　[和我交流](https://github.com/Builder0615/Builder0615/issues)
