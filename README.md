# 嘉立创EDA 投板前体检 Skill（DFM + BOM 检查）

#嘉立创EDA AI生态热身赛

一个面向 Claude Code / Codex / Trae / Qoder 等 SKILL.md 兼容 Agent 的 Skill：基于官方 [easyeda-cli-skill](https://github.com/easyeda/easyeda-cli-skill) 驱动嘉立创EDA专业版，在下单打板前自动完成：

1. 导出 BOM / 网表 / Gerber（通过嘉立创EDA CLI）
2. DFM 检查：线宽、线距、过孔、孔径、板边距离对照嘉立创常规工艺能力
3. BOM 检查：缺料号、封装与器件不一致、重复位号、未贴/替代料建议
4. 生成中文体检报告（问题清单 + 位置 + 修改建议），并可在原工程上按确认结果修复

## 目标用户
个人硬件开发者、学生、小团队：没有专职 DFM 工程师，投板前经常因线距/孔径/BOM 错误返工。

## 环境要求
- 嘉立创EDA专业版桌面客户端 v4.1.118+（国内版 `lceda-pro`）
- 已安装 easyeda-cli Skill
- Python 3.10+

## 安装
（开发中，见 docs/目标验收表.md）

## 测试案例
| 案例 | 输入 | 预期结果 |
|---|---|---|
| case1 | 555 呼吸灯板（官方练习题生成） | 0 个阻断项，报告生成成功 |
| case2 | 人为把一处线距改为 0.08mm | 报告指出该处线距不足并给出坐标 |
| case3 | BOM 删除一个料号、复制一个位号 | 报告列出缺料号与重复位号 |

## 模型兼容性
（逐家实测后填写：厂商、模型名称与版本、运行命令、结果）

## License
Apache-2.0
