# Rainbow Studio

A self-hosted badge service and a local-first Markdown editor, running on Cloudflare Workers.

一个自建的徽章服务，与一个完全在浏览器本地运行的 Markdown 编辑器。

[![build](https://rainbowcrr.de5.net/badge/build-passing-brightgreen)](https://rainbowcrr.de5.net/) ![Java](https://rainbowcrr.de5.net/v1/badge?label=Java&value=ready&icon=devicon%3Ajava&style=flat-square&labelColor=%23243044&color=%23e8751a) ![GitHub stars](https://rainbowcrr.de5.net/github/stars/cloudflare/workers-sdk)

## 在线入口

- **首页** · https://rainbowcrr.de5.net/
- **徽章工坊** · https://rainbowcrr.de5.net/studio
- **Markdown 编辑器** · https://rainbowcrr.de5.net/md

## 徽章工坊

生成可嵌入的 SVG 徽章，一条 URL 即是一枚徽章。

- 与 shields.io 参数兼容：将 `https://img.shields.io` 替换为 `https://rainbowcrr.de5.net`，现有 README 中的徽章链接可继续沿用
- 聚合多个矢量图标渠道，包含 Simple Icons 已移除的 Java 官方标；单色矢量图标支持自定义颜色
- 支持点击跳转、配置码、可编辑链接与公用模板，打开链接即可在他人配置的基础上继续调整
- 中文全角文本测宽与字体回退，长中文标签不会溢出
- 动态数据源：GitHub、npm、PyPI、crates.io、网址状态、Endpoint 与任意公开 JSON 接口

## Markdown 编辑器

文档内容仅在浏览器本地处理，不上传至服务端。

- 全量 GFM、数学公式、Mermaid 图表、目录与脚注，输入即时渲染
- GitHub / GitLab / Gitee / 简洁文档 四套渲染样式，一键切换
- 类 Office 功能区、查找与替换、大纲、批注、历史版本，桌面与移动端分别适配
- 代码块附带复制控件；可原生插入本站徽章
- 支持打开本地 `.md`、下载、复制渲染后 HTML、分享链接与打印导出 PDF

## 快速使用

在 Markdown 中插入一枚徽章：

```markdown
![build](https://rainbowcrr.de5.net/badge/build-passing-brightgreen)
```

让徽章可点击：

```markdown
[![build](https://rainbowcrr.de5.net/badge/build-passing-brightgreen)](https://rainbowcrr.de5.net/)
```

在 HTML 中：

```html
<img src="https://rainbowcrr.de5.net/badge/build-passing-brightgreen" alt="build passing">
```

完整配置请前往 [徽章工坊](https://rainbowcrr.de5.net/studio) 可视化生成。

## 截图

<!-- 将页面截图放入本仓库后，取消下方注释即可显示。
     建议文件：screenshot-studio.png（徽章工坊）、screenshot-md.png（编辑器）
<img src="screenshot-studio.png" alt="徽章工坊界面" width="720">
<img src="screenshot-md.png" alt="Markdown 编辑器界面" width="720">
-->

## 链接

- 首页：https://rainbowcrr.de5.net/
- 徽章工坊：https://rainbowcrr.de5.net/studio
- Markdown 编辑器：https://rainbowcrr.de5.net/md
- 图标渠道与许可：https://rainbowcrr.de5.net/v1/sources

<!-- 许可协议：如需开源，请在此指定（例如 MIT），并补充 LICENSE 文件。 -->
