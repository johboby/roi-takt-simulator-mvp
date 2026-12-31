# 工位级 ROI 与节拍仿真器 · 项目详解

> 工位级 ROI 与节拍仿真器的单文件 Web 原型：按工位拆解节拍（takt）与投入产出，快速测算自动化/改善方案的 ROI 与产能瓶颈。

## 项目定位

工位级 ROI 与节拍仿真器的单文件 Web 原型：按工位拆解节拍（takt）与投入产出，快速测算自动化/改善方案的 ROI 与产能瓶颈。

## 核心能力

- 按工位拆解节拍时间与工时，自动识别产能瓶颈工位
- 录入自动化/改善方案的投资与收益参数，即时测算 ROI 与回收期
- 方案前后对比：节拍、产能、人力投入一并呈现
- 单文件 HTML，零依赖、零联网，打开即用

## 上手指南

直接用浏览器打开 `index.html` 即可，无需安装依赖。

## 目录说明

| 路径 | 说明 |
|---|---|
| `index.html` | 单文件 Web 原型，全部逻辑内嵌 |

## 常见问题

**节拍数据从哪来？**

从产线实测或工时表录入；MVP 不采集数据，只做测算与对比。

**能算整线吗？**

按工位逐个录入后汇总，瓶颈工位与整线产能自动得出。

## 相关仓库

- [fewshot-changeover-mvp](https://github.com/johboby/fewshot-changeover-mvp)
- [product-mvp](https://github.com/johboby/product-mvp)
- [llm-unit-economics-mvp](https://github.com/johboby/llm-unit-economics-mvp)

## 支持与交流

- 公众号：揽月界
- 邮箱：samhoclub@163.com
- 微信：cy321one
- 博客：https://johboby.github.io/lanyuejie-blog/
