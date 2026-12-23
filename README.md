**简体中文** · [English](README.en.md) · [日本語](README.ja.md)　｜　**私有工程** · [构建与验收](RELEASE.md)

![ReadWorkshop 0.1.26 · 阅读、批注、写作](media/cover-zh.png)

# 一本书库，两端共用的离线读写界面

ReadWorkshop 把 PDF、无 DRM 的 EPUB、摘录和 Markdown 手记放在本机。用户从一条批注回到原文时，程序需要找到**同一份文档里的那段文字**，不能只记一个可能因换字体而改变的页码。这也是本版处理重排、切换窗口和恢复书库时要保护的内容。

**0.1.26**　Windows 根据 GPU 性能调整自定义窗口边框和缩放动效。桌面版为界面和阅读提供未经修改的 Noto Sans SC 与 Noto Serif SC（OFL-1.1），字体不可用时回退到系统字体。重排页面的页码上移，给底部留出更多空间。

> **仅限授权维护者。** 这是 0.1.26 的独立构建快照，不等于主线已合并或产品已发布。不要公开此仓库、源码归档、构建记录或未签名 APK。

![Windows 夜间写作实图：Markdown 源码与本地流程图预览](media/writer-zh.png)

## 从哪里开始

| 任务 | 入口 | 改动时必须保留 |
| --- | --- | --- |
| 交互与语言 | [界面](src/web/shell/desk.js) · [文案](src/web/shell/words.js) | 中、英、日的标签、快捷键提示和朗读名称一起改。切换语言不翻译已有内容。 |
| 阅读与图表 | [阅读器](src/web/shell/reader.js) · [流程图](src/web/markdown/flow-layout.mjs) | 页码不遮原页，双击开书不误选，图表预览不改 Markdown 原文。 |
| 书库与保存 | [书库](src/web/shell/library.mjs) · [原件写回](src/web/shell/source-save.mjs) | 本地工作副本、另存、写回是三件事。临时恢复批次不进全库备份。 |
| 平台边界 | [Windows](src/native/windows/desk.cpp) · [Android](src/native/android/src/DeskActivity.java) | 仅处理用户授权的本地文件。界面使用内嵌资源，不能依赖在线脚本。 |

## 本版交接

- **Windows x64**：同一 EXE，三种当前用户 MSI 和一个独立书库 ZIP。阅读设置可切换语言，日文菜单给「名前を付けて保存…」留出完整一行。尚未签名。
- **Android**：`app.readworkshop`，API 28 起、目标 35。构建结果是对齐后的未签名 APK，不能安装。离线内页测试不是 Android 真机或系统文件选择器验收。
- **格式边界**：DOCX/XLSX 是内容预览，Windows OCR 依赖本机语言。不要把这些能力写成完整 Office 编辑、任意中文 PDF 改字或保真转换。

[构建命令和未验项目](RELEASE.md) · [输入指纹](release/INPUTS.sha256) · [依赖与声明](release/dependencies.json) · [成品校验记录](release/build.json)
