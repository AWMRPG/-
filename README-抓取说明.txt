UsefulTools 网站大全 —— 线上部署文件抓取包
源站：https://gkoeg7gx0vhp.meoo.info/
抓取时间：2026-12-07

说明
----
该站点是用 Vite 打包好的前端成品（React + 单文件 bundle），服务器上并不对外开放源码工程，
因此本包内容是"部署在服务器上的全部可访问文件"的完整快照，而不是原始 src/ 源码。

目录结构
--------
index.html                      首页（SPA 入口，含主题预加载脚本）
assets/index-CDc9sDG1.js        打包后的主程序（约 1.0 MB，含全部业务逻辑与页面）
assets/index-D8mR3H6H.css       打包后的样式（约 85 KB）
favicon-32.png                  站点图标
favicon-512.png                 站点大图标（Apple Touch Icon）
logo-64.png                     站内使用的 logo 图

未包含 / 404 的文件
--------------------
robots.txt、manifest.json、sitemap.xml 均返回 404，站点无这些文件。
打包产物中没有额外的静态资源引用（无图片/字体/动态 chunk），所以上面就是全部文件。

如何使用
--------
解压后直接用浏览器打开 index.html 可能因浏览器对本地 file:// 的限制而白屏，
建议放到任意 Web 服务器或用 nginx/静态托管跑起来访问；也可以本地执行：
  python3 -m http.server 8000
然后访问 http://127.0.0.1:8000/

注意
----
JS 是压缩混淆后的构建产物，若要修改功能需要反编译/还原，
或者拿回原始工程源码重新构建，直接改 bundle 的可读性很差。
