# 工位级 ROI 与节拍仿真器

> 工位级 ROI 与节拍仿真器的单文件 Web 原型：按工位拆解节拍（takt）与投入产出，快速测算自动化/改善方案的 ROI 与产能瓶颈。

**在线阅读**：[GitHub](https://github.com/johboby/roi-takt-simulator-mvp) ｜ [Gitee](https://gitee.com/deepcy/roi-takt-simulator-mvp) ｜ [GitCode](https://gitcode.com/a313136031/roi-takt-simulator-mvp)
**在线体验**：[Web 原型（GitHub Pages）](https://johboby.github.io/roi-takt-simulator-mvp/)
**详细文档**：[docs/index.md](docs/index.md)

![GitHub](https://img.shields.io/badge/GitHub-johboby-181717?logo=github) ![Gitee](https://img.shields.io/badge/Gitee-deepcy-C71D23?logo=gitee) ![GitCode](https://img.shields.io/badge/GitCode-a313136031-0096FF) ![License](https://img.shields.io/badge/License-MIT-green)

## 项目简介

工位级 ROI 与节拍仿真器的单文件 Web 原型：按工位拆解节拍（takt）与投入产出，快速测算自动化/改善方案的 ROI 与产能瓶颈。

**关键词**：ROI 测算 · 节拍 · takt · 产能瓶颈 · 工位 · 仿真 · 精益改善

## 功能特性

- 按工位拆解节拍时间与工时，自动识别产能瓶颈工位
- 录入自动化/改善方案的投资与收益参数，即时测算 ROI 与回收期
- 方案前后对比：节拍、产能、人力投入一并呈现
- 单文件 HTML，零依赖、零联网，打开即用

## 快速开始

直接用浏览器打开 `index.html` 即可，无需安装依赖。

## 目录结构

```
index.html                   单文件 Web 原型，全部逻辑内嵌
```

## 常见问题

**节拍数据从哪来？**

从产线实测或工时表录入；MVP 不采集数据，只做测算与对比。

**能算整线吗？**

按工位逐个录入后汇总，瓶颈工位与整线产能自动得出。

## 相关项目

- [fewshot-changeover-mvp](https://github.com/johboby/fewshot-changeover-mvp) — 面向中小加工厂的换型异常适配工具链
- [product-mvp](https://github.com/johboby/product-mvp) — 产品 MVP 定义、验收文档与构建工具包
- [llm-unit-economics-mvp](https://github.com/johboby/llm-unit-economics-mvp) — 把 token 单价、缓存与边际成本拆开算清楚

## 联系与交流

- **公众号**：揽月界（企业介绍与产品动态）
- **邮箱**：samhoclub@163.com
- **微信**：cy321one
- **博客**：https://johboby.github.io/lanyuejie-blog/
- **问题反馈**：提交 [Issues](https://github.com/johboby/roi-takt-simulator-mvp/issues)，或通过邮箱/微信联系
