# Ting · 中文教学工作台

## v1.0
原始单文件。SHA-256 为 0e6965c93148a72693a623509c5120921cfded8714e2fc3a62d7db04abd3a1fa。
字表复现说明见 ATTRIBUTION.md，许可见 ICU-LICENSE.txt。

## v1.1
- 本地 PDF 讲义。仅在当前页面内存中读取，刷新后需重新选择。通过 HTTP 或 HTTPS 打开，保留 pdfjs 目录。PDF 内容不加入备份或总结，原生讲义仍参与总结。
- 讲义可手填英文，默认隐藏。
- 白板按实际渲染尺寸分页。旧记录进入第一页。历史页新增页面会插入当前页之后。字号、简繁与窗口变化保持分页，溢出可滚动。单页 PNG 和整堂 ZIP 均为排版后的文字图片。极长页面可能超过浏览器画布上限，请保留 JSON 备份。
- 沿用 ting-studio-prototype-01，增加 page、pages 及条目页号。更新或回滚前下载备份。旧版只显示合并列表，切勿用旧版编辑新版数据。不同设备、浏览器、域名和本地文件不共享记录。同一网站来源下的页面可能访问本地存储，建议使用独立浏览器配置并定期离线备份。
- PDF.js 来自 npm pdfjs-dist 5.4.624，Mozilla Foundation，Apache-2.0，见 pdfjs/LICENSE。保留字体、CMap、ICC、Wasm 各自的许可证和代码版权头。
