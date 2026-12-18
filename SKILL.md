---
name: wish2board
description: 许愿式硬件开发。用户用一句话描述想要的硬件时，在嘉立创EDA专业版中生成原理图、PCB、BOM 与制造文件；用户追加或变更需求时，在原工程上增量改版，保留锁定约束并复验受影响指标。依赖 easyeda-cli Skill。
---
# Wish2Board

## 新建
1. 运行 easyeda-cli 的检测脚本，确认客户端 ≥ 4.1.118；以本机 `lceda-pro --help` 为准发现命令，不凭记忆。
2. 把需求拆成 spec.yaml：功能、供电、尺寸、成本、结构约束；不确定的项向用户提问，不要臆造。
3. 选型写入 parts.yaml，优先嘉立创基础库。
4. 按模块生成网表 IR，通过 Source API 写入原理图，等待落盘屏障后再进行 PCB。
5. 布局布线，运行 ERC/DRC，再运行 `python scripts/verify.py` 做 DFM/BOM/指标复验。
6. 导出 BOM、Gerber、坐标文件，生成中文设计报告。

## 改版
1. 读取现有 spec.yaml，生成 spec diff 给用户确认。
2. 只修改受影响模块；`lock: true` 的器件、网络、板框不得改动。
3. 重跑受影响的复验，输出改版报告（改了什么、为什么、复验结果、锁定项校验）。

## 冲突
需求无法同时满足时，停止修改工程，列出冲突与 2~3 个替代方案，等用户选择。
