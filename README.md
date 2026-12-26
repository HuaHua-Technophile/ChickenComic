<div align="center">

[![紙櫻漫畫项目封面。空白分格纸、櫻花与紫色霓虹。](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/ChickenComic@main/docs/showcase/banner.webp)](https://huahua-technophile.github.io/ChickenComic/)

</div>

<h1 align="center"><a name="紙櫻漫畫-chickencomic"></a><a name="-紙櫻漫畫-chickencomic"></a>🌸 紙櫻漫畫 ChickenComic</h1>

<div align="center">
  <a href="#guide-4"><img alt="Vue 3" src="https://img.shields.io/badge/Vue%203-6252ac?style=flat-square"></a>
  <a href="#guide-5"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-087c90?style=flat-square"></a>
  <a href="#guide-3"><img alt="漫画阅读器" src="https://img.shields.io/badge/%E6%BC%AB%E7%94%BB%E9%98%85%E8%AF%BB%E5%99%A8-7250bd?style=flat-square"></a>
</div>

<div align="center">

*霓虹就像紙上綻放的櫻花，觸手可得。*

</div>

<div align="center">

紙櫻漫畫是一个面向手机浏览器的漫画阅读前端。可以从首页、分类、排行或搜索找到作品，打开封面查看章节，再进入纵向阅读页。阅读时可以单独调节页面亮度。

</div>

<p align="center">
  <a href="#昼夜两套界面"><strong>主题对照</strong></a> · <a href="#从找作品到读一话">试读一话</a><br>
  <a href="#在本机打开">本机调试</a> · <a href="https://huahua-technophile.github.io/ChickenComic/">项目介绍</a>
</p>

<a name="昼夜两套界面"></a>

## 🌗 昼夜两套界面

下面是[旧版 README](https://github.com/HuaHua-Technophile/ChickenComic/blob/f17e0f0e47bd76484962e8bfc5bc602994cd3987/README.md)里的两张设置页截图。暗色用深蓝和深紫，亮色换成浅粉与浅蓝。上方封面是为项目介绍生成的插图。

<div align="center">

[![同一版的设置页对照。左为深蓝、深紫界面，右为浅粉、浅蓝界面。](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/ChickenComic@main/docs/showcase/themes-side-by-side.jpg)](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/ChickenComic@main/docs/showcase/themes-side-by-side.jpg)

</div>

<div align="center">

查看原尺寸：[暗色设置页](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/ChickenComic@main/docs/showcase/settings-dark.webp) · [亮色设置页](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/ChickenComic@main/docs/showcase/settings-light.webp)

</div>

<a name="从找作品到读一话"></a>

## 📖 从找作品到读一话

> **作品详情 → 章节列表 → 纵向阅读**

从设置页切换主题，回到首页或分类找一部作品。读完这一话后，可以沿原路回到章节页，也可以在阅读页直接选下一话。

- **找作品。** 从分类和排行榜逛起，或从搜索页输入标题。
- **选章节。** 在作品详情查看章节列表。在阅读页也可以打开列表，直接跳到另一话。
- **调整阅读方式。** 在纵向阅读页调亮度、开关双指缩放，或选择自动滚动速度。触摸阅读区会停止自动滚动。

<a name="阅读页上哪些地方可以调"></a>

<a name="guide-3"></a>

## 🎛️ 阅读页上哪些地方可以调

先从作品页进入有内容的一话，再打开阅读设置。仓库里的两张昼夜图是历史设置页，适合看主题和控件。实际的阅读区域、章节列表和手势则在对应组件里。

| 情况 | 界面里的入口 |
| --- | --- |
| 页面太亮，或想换配色 | 设置页可切换昼夜主题。阅读页也有亮度调节，主要改变当前页面的暗色遮罩。 |
| 想按自己的速度往下读 | 阅读页包含自动滚动控制。要跳到别的一话，可以从章节列表直接选。 |
| 一块分镜太小 | 移动端阅读组件有双指手势，可在阅读区放大查看。 |

两张设置截图避开作品画面，因此可以对照界面而不必加载第三方漫画。如果作品或章节列表为空，请先看[数据从哪里来](#数据从哪里来)的排查顺序。

<a name="在本机打开"></a>

<a name="guide-4"></a>

## 🛠️ 在本机打开

前端用 Vue 3 和 TypeScript 编写，由 Vite 提供开发服务。用 Node.js 和 npm 按仓库的锁文件安装依赖：

```sh
git clone https://github.com/HuaHua-Technophile/ChickenComic.git
cd ChickenComic
npm ci
npm run dev -- --host 127.0.0.1
```

打开终端显示的开发地址。桌面浏览器可先切到约 390 像素宽的手机视口，再从首页进入作品详情和章节。

运行 `npm run build-only` 可生成 `dist/`，再用 `npm run preview` 查看构建结果。`npm run build` 还会执行类型检查，目前会遇到仓库已有的 `src/components/chapterComponent.vue.js` 所触发的 `TS6504`。

### 数据从哪里来

作品、排行榜、章节和图片依赖第三方服务。当前源码中的请求入口见 [`src/api/http.ts`](src/api/http.ts)，上游服务的状态会影响数据加载。

如果本地页面能打开，但列表、章节或图片没有载入，可在浏览器开发者工具的「网络」面板查看失败的请求，先确认是书目数据还是图片地址加载失败。若终端在构建阶段报 `TS6504`，则按上面的命令单独打包前端。

<a name="源码入口"></a>

<a name="guide-5"></a>

## 📂 源码入口

- [`src/views/SearchInput.vue`](src/views/SearchInput.vue) 和 [`src/views/ComicClassification.vue`](src/views/ComicClassification.vue) 是搜索与分类入口。
- [`src/views/comicCover.vue`](src/views/comicCover.vue) 是作品详情和选章页。
- [`src/views/ContentView.vue`](src/views/ContentView.vue) 实现阅读手势、自动滚动、章节切换和亮度蒙版。
- [`src/stores/theme.ts`](src/stores/theme.ts) 管理亮暗主题，[`src/router/index.ts`](src/router/index.ts) 定义应用路由。
