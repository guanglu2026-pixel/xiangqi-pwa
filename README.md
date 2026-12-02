# 象棋练习助手 V0.6 — PWA

独立的静态网页版本，复用 V0.5 的 JJ 模板与基础引擎规则（移植为 JavaScript）。仅用于练习、复盘或明确允许辅助的对局。无服务器算棋、无账号、无 Apple 签名、无跨 App 实时采集。不包含 Pikafish 或 WebAssembly 引擎。

## 仅用 iPhone 部署
1. 在“文件”App 中解压 ZIP。打开 Safari 的 github.com，登录或注册 GitHub，创建 public 仓库（例如 xiangqi-pwa）。
2. 在仓库 Add file > Upload files 上传解压目录中的所有顶层网页文件（index.html、style.css、app.mjs、engine.mjs、recognize.mjs、worker.mjs、templates.json、manifest.webmanifest、sw.js、两个 PNG）。提交到 main。不要上传包含个人资料的原始截图；本项目未打包该截图。
3. Settings > Pages > Build and deployment > Source 选 Deploy from a branch，选择 main 和 /(root)，保存。此方式不需要上传 .github 或 tests。如果手机页面缺少设置，可尝试 Safari 请求桌面网站。也可在可信的 HTTPS 静态网站托管服务部署这些文件。
4. Pages 显示正式网址后，在 Safari 打开该网址，确认页面显示离线缓存已就绪。分享 > 添加到主屏幕（如有“作为网页 App 打开”选项则启用）。
5. 打开主屏幕图标，选择练习截图，点击识别，人工核对棋子和行棋方，然后本地分析。绿色箭头显示推荐走法。可通过编辑棋子选择框和点击交点修正识别。截图只在设备浏览器中处理。

可选：使用附带的 GitHub Actions 工作流时，将仓库 Pages Source 设为 GitHub Actions，并上传完整目录结构。部署后仍须验证实际网站。

## 本地开发
在本目录运行 `python3 -m http.server 8000`，打开 http://localhost:8000 。需要现代浏览器支持 ES modules、Canvas、module Worker；离线缓存需要 HTTPS 或 localhost。`node tests/test.mjs` 执行引擎测试。

## 限制
- JJ 模板来自单张 710×1536 截图；相同布局可自动尝试小范围偏移，其他布局需校准，不能保证准确率。识别未知格标为 ?；FEN 校验失败时禁止分析。用户须核对结果，识别程序不是棋谱历史重建器。
- 默认红方行棋，须手动选择实际行棋方。FEN 历史计数为占位值，不处理长将长捉或重复裁决。
- JavaScript 基础引擎采用材料/兵卒位置估值和 Alpha-Beta，限时迭代加深，分值为当前行棋方视角，不代表胜率；推荐只是已完成搜索的最佳候选。
- 当前仅运行 Node.js 测试和原始图像像素测试，尚未验证 iPhone Safari 的交互、安装、缓存和实际运行时间。尚未部署公开站点。首次使用需要联网，系统可能清理离线缓存。
