Noto Sans SC 字体指南

建议：将 Noto Sans SC 字体文件放在本目录下（`docs/fonts/`），以便在离线或无法访问 Google Fonts 时作为回退。

推荐文件（示例文件名）：
- NotoSansSC-Regular.otf
- NotoSansSC-Bold.otf

如何获取（示例）：

1) 从 Google Noto 字体项目下载（网页方式）
   https://fonts.google.com/specimen/Noto+Sans+SC

2) 使用命令行（示例 - 需自行确认字体许可和 URL）：

   # 使用 wget 下载 (示例链接，请在网页上确认最新下载链接)
   wget -O NotoSansSC.zip "https://noto-website-2.storage.googleapis.com/pkgs/NotoSansSC-unhinted.zip"
   unzip NotoSansSC.zip -d ./NotoSansSC
   cp ./NotoSansSC/*.otf ./

或者：

   # 使用 curl 下载
   curl -L -o NotoSansSC.zip "https://noto-website-2.storage.googleapis.com/pkgs/NotoSansSC-unhinted.zip"
   unzip NotoSansSC.zip -d ./NotoSansSC
   cp ./NotoSansSC/*.otf ./

构建注意：
- mkdocs 会将 `docs/` 目录下的静态文件包含到最终站点（例如 `site/fonts/...`），确保 `docs/fonts/` 在构建前包含字体文件。
- 如果你使用自定义部署或 CDN，确认 `/fonts/` 路径在最终站点上可访问。

替代方案：
- 如果不能包含字体文件，可以仅依赖 Google Fonts（上面 `custom.css` 中已包含远程加载）。
- 也可以使用其他中文字体文件，修改 `custom.css` 中 `@font-face` 的文件名和 `font-family`。

许可提示：
- Noto 字体基于 SIL Open Font License (OFL)，可嵌入使用，但请务必自行核查许可要求以满足你的使用场景。
