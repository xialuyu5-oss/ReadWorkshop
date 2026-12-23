**简体中文** · [English](README.en.md) · [日本語](README.ja.md)　｜　**私有工程** · [构建与验收](RELEASE.md)

![ReadWorkshop 0.2.0 · 阅读、批注、写作](media/cover-zh.png)

# 一本书库，两端共用的离线读写界面

ReadWorkshop 把 PDF、无 DRM 的 EPUB 与 AZW3/MOBI、Office 文稿（DOCX/XLSX）、摘录和 Markdown 手记放在本机。用户从一条批注回到原文时，程序需要找到**同一份文档里的那段文字**，不能只记一个可能因换字体而改变的页码。这也是本版处理重排、切换窗口和恢复书库时要保护的内容。

**0.2.0**　新增 PDF 元数据清理、页眉页脚与斜向水印、页面图片 ZIP 批量导出、当前页插图、多页批量离线 OCR 与双击空白边缘切白边；新增净室无 DRM AZW3/MOBI 阅读（严格拒止 DRM）、DOCX 未知 XML 保留式段落/表格写回与 XLSX 多工作表 37 函数实时重算网格；书架升级 Neat Reader 风格图书分组、电子书封面与 PDF/DOCX/XLSX 首页实时缩略图、独立全宽分类行、原生日语字体栈及应用品牌/常见分类名离线三语联动（`阅读工坊` / `ReadWorkshop` / `読書工房`）；新增默认关闭的四要素自选目录/`.rwsync` 增量幂等同步与临时局域网传书（默认零监听端口）；Windows 支持 `--commercial` `OS/2.fsType` 字体嵌入门禁与 `--sign-sha1` Authenticode 签名链，Android 支持 `--android-keystore`（APK Signature Scheme v3/v2）直出可安装签名包及新格式系统关联（零权限）。

> **仅限授权维护者。** 这是 0.2.0 的独立构建快照，不等于主线已合并或产品已发布。不要公开此仓库、源码归档、构建记录或未签名 APK。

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
- **Android**：`app.readworkshop`，API 28 起、目标 35，请求权限 `0` 项，系统桌面名按语言显示 `阅读工坊` / `ReadWorkshop` / `読書工房` 并支持 PDF/EPUB/DOCX/XLSX/AZW3/Markdown 系统打开与分享。默认产出对齐未签名包，传入本地密钥库可由 `apksigner` 直出 v3 签名可安装包 `ReadWorkshop-0.2.0-Android.apk`（已在 Android 16 模拟器飞行模式完成 SAF 多格式导入与重启持久化实测；物理各厂商 ROM 真机仍待人工抽检）。
- **格式边界**：DOCX/XLSX 为结构化近似预览与保未知 XML 节点的受控文本/单元格公式写回（37 个常用函数实时重算，未支持函数保留原缓存值），不是完整桌面排版套打套件；AZW3/MOBI 仅支持无 DRM 个人副本；Windows 离线 OCR 依赖本机已安装识别语言。自选同步与局域网传书默认关闭且零后台外联。

[构建命令和未验项目](RELEASE.md) · [输入指纹](release/INPUTS.sha256) · [依赖与声明](release/dependencies.json) · [成品校验记录](release/build.json)
