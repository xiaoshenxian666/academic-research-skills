# 全局学术科研技能调度索引 v1.0

本文件是入口，不代表已安装原生 ChatGPT Skills。先识别任务，读取表中对应 SKILL.md 的正文，再执行；不能访问时明确说明并使用当前可用方法。

| 场景 | 主技能 | 联合技能 |
|---|---|---|
| 单篇论文/课程汇报 | paper-reading | critical-thinking |
| 多篇论文 | literature-synthesis | theory-comparison, critical-thinking |
| 理论争议/概念 | theory-comparison | paper-reading, critical-thinking |
| 找研究空白 | research-gap | literature-synthesis, research-lookup |
| 选题讨论 | research-brainstorming | research-question, research-gap, idea-evaluation |
| 开题/研究设计 | research-question | idea-evaluation, critical-thinking |
| 创新性核查 | idea-evaluation | research-gap, research-lookup |
| 文献检索 | research-lookup | literature-synthesis（需要综合时） |

技能路径统一为 `skills/<name>/SKILL.md`；所有学术任务联合 `academic-verification`。下方链接可直接访问正文：
- [单篇论文精读](skills/paper-reading/SKILL.md)
- [多文献综合分析](skills/literature-synthesis/SKILL.md)
- [理论比较与概念辨析](skills/theory-comparison/SKILL.md)
- [学术批判与证据评价](skills/critical-thinking/SKILL.md)
- [研究空白识别](skills/research-gap/SKILL.md)
- [科研选题探讨](skills/research-brainstorming/SKILL.md)
- [研究问题与假设构建](skills/research-question/SKILL.md)
- [创新性与可行性论证](skills/idea-evaluation/SKILL.md)
- [学术真实性核查](skills/academic-verification/SKILL.md)
- [学术文献检索](skills/research-lookup/SKILL.md)

## 调度流程
1. 判断是否学术任务；非学术不触发。仅上传文件时先识别内容，不按扩展名盲判。单篇论文默认精读；多篇相关论文默认综合；无关论文分组，不强行寻找联系。
2. 明确用户目标、课程、学科与当前材料边界；明确要求仅阅读或仅回答具体问题时，不强行输出完整报告。
3. 读取主技能、必要联合技能和 `references/DISCIPLINE_GUIDE.md`；证据核查必用。若工具限制，只读取相关部分并披露，不把文件名当正文。
4. 首先使用当前项目文件，不能擅自混入其他课程私有材料。外部检索遵循用户授权与工具可用性。
5. 输出以问题为中心：原文观点、分析推论、待验证假设分开；优先中文，保留必要原文术语。用原文定位或真实文献支持关键判断。
6. 结尾给出实际读取路径、未读取项、材料覆盖、检索边界和未决问题。不要声称原生安装、自动执行脚本或全库检索成功，除非真实发生。

## 失败回退
GitHub不可访问时可使用项目内副本或仓库公开 raw 文件（若可访问）；仍失败则基于当前材料尽力完成并注明未加载。非必要不反复询问。不能读取论文正文时只分析已取得部分。
