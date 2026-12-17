# Ionfog Lab

可独立使用的交互组件与设计实验。第一项实验是从 [Ionfog 简历](https://ionfog.github.io/resume/) 提取的粒子雕塑。

[展示页](https://ionfog.github.io/ionfog-lab/) · [设计规范](design/README.md) · [维护指引](AGENTS.md)

## 直接使用

下载并解压仓库，打开 index.html 即可体验。也可以在仓库根目录运行 `python -m http.server 4321 --bind 127.0.0.1` 并访问 http://127.0.0.1:4321/ 。展示页无需构建、框架或第三方脚本。

把 [components/particles](components/particles) 复制到自己的静态网站，按页面位置调整相对路径。

```html
<link rel="stylesheet" href="./components/particles/particles.css">
<div data-particle-stage data-speed="0.09"></div>
<script defer src="./components/particles/particles.js"></script>
```

脚本在加载时寻找所有容器并填入控件。每页只需引入一次。容器请留空，使用浅色背景。当前适用于随页面加载和卸载的静态内容，未实现单页应用反复挂载时的事件清理。

| 属性 | 默认行为 | 调整方式 |
| --- | --- | --- |
| data-speed | 主轴每秒旋转 0.09 弧度 | 0 至 1。设为 0 仍有轻微摆动，完全静止请按暂停 |
| data-quality | 初始视口不超过 720px 时 28,800 点，其余 57,240 点 | low 固定 12,480 点。重新加载后生效 |

## 操作与原理

拖动旋转，轻点散开，按钮切换结点、球体和环面。每个粒子保存三组坐标，用平滑插值改变权重，受阻尼的位移负责散开和重组。系统开启减少动态效果时默认暂停，仍可切换形态。离开视口时停止连续绘制。

WebGL 不可用时 Canvas 2D 抽样绘制，二者都失效时保留静态 SVG。容器的 data-render 显示 webgl、canvas 或 fallback。点数为配置值，实际帧率取决于设备。

## 来源与发布

渲染逻辑改编自 [Ionfog 的 sculpture.ts](https://github.com/ionfog/ionfog.github.io/blob/2df7e7b63296afcdb8e01ccf4c8744a4dafd017e/src/scripts/sculpture.ts)，独立封装了页面结构、样式、播放与配置。与原站分开维护，不会自动同步。未附带原站字体，也未额外授予开源许可。

GitHub Pages 使用 main 分支根目录。发布前检查仓库内容均适合公开。
