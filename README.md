<div align="center">

# Tcm-archive

**海外流散中医古籍数字典藏总库 · Overseas Chinese TCM Ancient Books Archive**

[![Live Archive](https://img.shields.io/badge/Live%20Archive-GitHub%20Pages-9E2A2B.svg)](https://amerio0902.github.io/Tcm-archive/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Works: 1,764](https://img.shields.io/badge/Canonical%20Works-1%2C764-18181B.svg)](https://amerio0902.github.io/Tcm-archive/)
[![Holdings: 1,934](https://img.shields.io/badge/Holdings-1%2C934-1E6B52.svg)](https://amerio0902.github.io/Tcm-archive/)

在线访问地址：**[https://amerio0902.github.io/Tcm-archive/](https://amerio0902.github.io/Tcm-archive/)**

</div>

---

## 项目简介

`Tcm-archive` 是海外流散中文中医古籍（1912 年以前纯中国刊本与抄本，不含日刻本/和方书及朝越医籍）的纯静态在线检索与版本聚合展示站点，支持直接部署于 GitHub Pages。

- **典藏规模**：聚合 **1,764 部规范作品（Works）**、**1,934 条海外馆藏版本（Holdings）**，覆盖全球四大洲 **21 家海外及港澳台图书馆**。
- **专题与筛选**：支持按 **温病专题（69 部）**、**奇症怪病专题（90 部）**、**300 本分层主实验集**、**多页开放全文书影（407 部）**、**跨馆多版本聚合**、朝代区间、大洲与馆藏机构实时联合检索。
- **版本详情与直链**：点击任意作品展开多版本对比抽屉，提供原馆编目页、IIIF / 开放书影入口及索书号、年代、稀见度等完整书目元数据。

## 数据来源

本档案库底层书目数据由配套开源采集工具 **[overseas-tcm-harvester](https://github.com/Amerio0902/overseas-tcm-harvester)** 通过各图书馆公开开放接口（Blacklight / Ex Libris Primo VE / SRU MARCXML / REST JSON / IIIF）采集并经 3NF 规范化聚合生成。

## 目录结构

```text
Tcm-archive/
├── index.html          # 纯前端典藏检索与多版本聚合界面
├── data/
│   └── catalog.json    # 规范化作品与馆藏静态数据包（1,764 部作品 / 1,934 条馆藏）
├── .nojekyll           # 禁用 Jekyll 处理，直接托管静态文件
├── LICENSE             # MIT License
└── README.md
```

## 本地预览

```bash
python -m http.server 8080
# 浏览器打开 http://127.0.0.1:8080
```
