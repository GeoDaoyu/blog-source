---
title: dsh 定时发送插件
date: 2026-11-27 12:20:00
tags:
- dsh
- deepseek
- harness
- 插件
categories:
- AI
---
上一篇《dsh 延时任务》里，躲峰时靠的是一段约束提示词。

现在做成了插件，代码在 GitHub，包发了 npm。
<!-- more -->
## 用法

输入框里写好要做的事。

点「定时发送」，选个时间，再点「安排发送」。到点才把这段原文发出去。

快捷时间是下一个谷时起点，12:00 或 18:00。

![定时发送](/images/dsh-schedule-send/picker.png)

只能建一次性任务，最远 24 小时。附件不跟着走。

## 装

```bash
dsh plugin --profile web add dsh-schedule-send
```

也可以在 Web 或 Desktop 的插件页里搜名字安装，装完刷新页面。

需要 DSH 0.2.2-rc.1 以上。

## 地址

https://github.com/GeoDaoyu/dsh-schedule-send

https://www.npmjs.com/package/dsh-schedule-send
