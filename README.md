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

<a href="https://github.com/Builder0615/phonebridge"><img align="right" width="21%" src="assets/portfolio/phonebridge.svg" alt="PhoneBridge 多设备投屏"></a>

### [PhoneBridge](https://github.com/Builder0615/phonebridge) · 快投屏

在 macOS 和 Windows 上给每台手机开一个投屏窗口。操作 Android 设备时，键鼠只控制当前选中的那台。

`Rust` `Tauri 2` `React`　 [下载桌面版 ↗](https://github.com/Builder0615/phonebridge/releases/latest)

<details>
<summary>连接手机与排查问题</summary>

Android 通过 ADB 识别设备，使用 scrcpy 投屏。iPhone 通过 AirPlay 投屏，键鼠操作需单独配置。连接失败时，可以先用应用内的环境检查，再查看[故障排查指南](https://github.com/Builder0615/phonebridge/blob/main/doc/TROUBLESHOOTING.md)。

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

---

<a href="https://github.com/Builder0615/mask-book"><img align="right" width="21%" src="assets/portfolio/mask-book.svg" alt="mask-read 阅读扩展"></a>

### [mask-read](https://github.com/Builder0615/mask-book) · 阅读扩展

在 VS Code 侧栏选书，用快捷键在状态栏逐行阅读 EPUB、PDF 和 TXT 电子书。

`TypeScript` `VS Code API`　 [安装扩展 ↗](https://marketplace.visualstudio.com/items?itemName=builder0615.mask-read)

<details>
<summary>离线安装与常用快捷键</summary>

也可以从 [GitHub Releases](https://github.com/Builder0615/mask-book/releases/latest) 下载 VSIX，在 VS Code 中选择「从 VSIX 安装」。

| 默认快捷键 | 操作 |
| --- | --- |
| <kbd>Alt</kbd> + <kbd>←</kbd> / <kbd>→</kbd> | 上一行 / 下一行 |
| <kbd>Alt</kbd> + <kbd>↑</kbd> / <kbd>↓</kbd> | 上一章 / 下一章 |
| <kbd>Alt</kbd> + <kbd>Space</kbd> | 显示或隐藏阅读行 |

</details>

---

- **[来财](https://github.com/Builder0615/money-income-release)** · 分析本地导入的 Amazon 运营报告，提供桌面版下载。
- **[Cat Download](https://github.com/Builder0615/cat-download)** · 基于 OmniGet（现 [LibreGet](https://github.com/OpenSelena/libreget)）二次开发的下载工具。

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

**联系我**　[daihao20000615@gmail.com](mailto:daihao20000615@gmail.com)

[浏览全部公开仓库 →](https://github.com/Builder0615?tab=repositories)　·　[和我交流](https://github.com/Builder0615/Builder0615/issues)
