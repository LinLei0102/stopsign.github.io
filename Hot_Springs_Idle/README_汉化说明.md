# 温泉放置（Hot Spring Idle）简体中文本地化

## 来源

- 上游原仓库：https://github.com/StopSign/stopsign.github.io
- 个人复刻（Fork）：https://github.com/LinLei0102/stopsign.github.io
- 原版在线试玩：https://stopsign.github.io/Hot_Springs_Idle/

## 启动方式

直接用现代浏览器打开本目录下的 `index.html` 即可。游戏运行所需的 `decimal.js` 与 `fflate` 已放入 `vendor/`，可离线运行。

## 语言切换

进入游戏 **Options / 选项** 标签页，在 **语言 / Language** 一栏选择“简体中文”或“English”。切换会自动保存当前设置并刷新页面；默认语言为简体中文，选择结果保存在浏览器本地。

## 汉化说明

- `i18n_zh.js` 是运行时简体中文本地化层：内置约 2000 条文本词条与约 500 条动态消息规则，覆盖界面、提示、技能/建筑说明、离线结算、教程与动态状态。
- 少数需要拼接 HTML/图标的显示函数做了显示层汉化，包括狐穴队列提示、客人日志/当前客人、收集进度、升级额外信息与灵体默认名称；不更改玩法逻辑、存档结构和存档键。
- `index.html` 已设为 `zh-CN`，并加载本地化的脚本与本地依赖。
- 资源与核心术语采用统一译名，例如：Okami＝大神、Kitsune＝狐灵、Audacity＝胆魄、Clout＝威势、Fake Tears＝假泪、Malice＝恶意、Outrage＝暴怒、Desensitized＝麻木、Fury＝狂怒、Sandal＝木屐、Clone＝分身、Prestige＝转生。
- 游戏内品牌名、Discord、Steam、按键名（Shift）等保留原文。

## 验证

已使用无头 Edge 浏览器检查：页面正常加载；简体中文模式下标题、初始界面、动态波次、教程、离线结算、狐穴队列、客人面板与资源进度提示均为中文；English 模式下恢复原版英文，切换后语言偏好可跨刷新保存。
