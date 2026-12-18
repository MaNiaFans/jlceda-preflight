---
name: jlceda-preflight
description: 嘉立创EDA投板前体检：通过嘉立创EDA CLI 导出 BOM/网表/Gerber，做 DFM 与 BOM 检查，输出中文问题清单，并在用户确认后修复复验。
---
# 嘉立创EDA 投板前体检

1. 先调用 easyeda-cli Skill 的检测脚本，确认客户端版本 ≥ 4.1.118。
2. 以本机 `lceda-pro --help` 为准发现命令，导出目标 .eprj3 的 BOM、网表、Gerber 到 ./out。
3. 运行 `python scripts/check.py ./out` 生成 report.md。
4. 向用户展示阻断项与建议；仅在用户确认后修改工程，修改后重新导出并复验。
