# Distilly 虚构人物演示

人物：林知远，虚构材料信息学研究员。所有消息与身份均为模拟，不对应真实人物或用户。

- `examples/lin-zhi-yuan/source.json`：12 条模拟发言，编号 M01–M12。
- `skills/colleague/lin-zhi-yuan/SKILL.md`：完整可读入口，包含工作方式与人格。
- `colleague-lin-zhi-yuan.skill`：ZIP 格式，只含自包含的 SKILL.md。

过程：按已安装 distilly 的 colleague 分析与构建提示提炼工作/人格内容，再用 tools/skill_writer.py --action create 生成标准产物。这是提示驱动的人物资料提炼，不是模型权重训练。各规则标注模拟来源；缺少证据的特征标为资料不足。

使用：解压 .skill，将 SKILL.md 放入目标宿主的技能目录中；具体安装方式取决于宿主。此样例未自动安装。
