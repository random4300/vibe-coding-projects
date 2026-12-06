# Vibe 大赏 · 创意编程作品集

抖音《Vibe 大赏》系列开源合集，持续收录 Three.js 与原生 WebGL 场景、光影实验和网页交互作品。每个项目都有可运行的源码和体验说明，已公开的创作提示词随对应作品提供。

[作品一览](#作品一览) · [本地运行](#本地运行) · [交流](#交流) · [许可证](#许可证)

[![三件作品的实机拼图，从左到右为《夕凪の街角》、Hearthlight 和《黑洞与紫罗兰》](./assets/portfolio-cover.jpg)](#作品一览)

## 作品一览

| 作品 | 介绍 | 源码 | 提示词与说明 |
| --- | --- | --- | --- |
| [Hearthlight](#hearthlight) | 驾驶旧皮卡穿过麦田，望向天际的黑洞与金色吸积盘 | [单文件 HTML](./aurum-r7-farmhouse/Aurum_R7_Cinematic_Farmhouse.html) | [作品说明](./aurum-r7-farmhouse/README.md) |
| [黑洞与紫罗兰](#黑洞与紫罗兰) | 宇航员驻足在风中的紫罗兰花海，望向地平线上流动的吸积盘 | [完整源码](./black-hole-and-violets/) | [作品说明](./black-hole-and-violets/README.md) |
| [夕凪の街角](#夕凪の街角) | 可以绕看、缩放并切换晴暮与雨天的日式微缩街景 | [单文件 HTML](./yunagi-street/yunagi-street-tram-shadows.html) | [作品说明](./yunagi-street/README.md) · [场景创作提示词](./yunagi-street/yunagi-street-prompt.md) |

### Hearthlight

旧皮卡沿着麦田间的公路行驶，黑洞的金色吸积盘横过天际，路边的农舍还亮着灯。你可以停下环视、调节焦距，也可以开启巡航继续向前。 [操作说明](./aurum-r7-farmhouse/README.md)

[![Hearthlight 实机画面，旧皮卡驶过金色麦田，黑洞与发光的吸积盘悬在天际](./aurum-r7-farmhouse/preview.jpg)](./aurum-r7-farmhouse/README.md)

### 黑洞与紫罗兰

暖金色的吸积盘横过地平线，紫罗兰在风中起伏。一位宇航员立在花海里，静静望着光环。

[![《黑洞与紫罗兰》实机画面，宇航员站在金色吸积盘下的花海中](./black-hole-and-violets/preview.jpg)](./black-hole-and-violets/README.md)

### 夕凪の街角

红白双节电车沿高架驶过。桥下拉面摊的橙光与贩卖机的青光落在同一条街上。切到雨天，湿路映出店招和窗灯，轨道沿着地块边缘渐渐没入雾中。

[![《夕凪の街角》晴暮实机画面，高架电车从亮灯的拉面摊旁驶过](./yunagi-street/preview.jpg)](./yunagi-street/README.md)

## 本地运行

- **Hearthlight** 下载完整 HTML 后双击打开。场景所需文件随 HTML 一起打包，可以离线体验。 [操作说明](./aurum-r7-farmhouse/README.md#运行)
- **《夕凪の街角》** 下载 HTML 后双击打开，保持联网以加载 CDN 上的 Three.js。 [运行说明](./yunagi-street/README.md#运行)
- **《黑洞与紫罗兰》** 下载或克隆仓库后，在项目目录用 Node.js 18 或更新版本运行 `node serve.mjs`。 [完整运行说明](./black-hole-and-violets/README.md#运行)

## 交流

欢迎来抖音交流复现结果和场景制作。账号 **-Oa0-**，抖音号 **71880851858**。

## 许可证

本仓库的作品代码采用 MIT 许可证。随作品提供的第三方库和素材按各自的条款使用。 [MIT 许可证](./LICENSE) · [《黑洞与紫罗兰》资源说明](./black-hole-and-violets/README.md#加压服资源)
