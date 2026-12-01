# Academic Research Skills｜中文科研技能库 v1.0

面向语言学、人文社会科学及其他学科的 ChatGPT 科研方法库。入口：[SKILL_INDEX.md](SKILL_INDEX.md)。十项独立技能，每项包含触发、操作流程和质量门槛；无需脚本或 API。来源见 [SOURCES.md](SOURCES.md)。

## 安装步骤（Windows 浏览器）
1. 解压 ZIP，进入 academic-research-skills 文件夹。不要把 ZIP 本身上传 GitHub。
2. 打开 https://github.com/new 或已有仓库 https://github.com/xiaoshenxian666/academic-research-skills 。仅上传技能，不上传私人课程文献。若已有仓库，先备份、检查同名文件，避免误覆盖。
3. 仓库首页选择 Add file → Upload files。将解压目录内部的文件和 skills、references 文件夹拖入上传区域，确保根目录直接出现 SKILL_INDEX.md，而非多套一层文件夹。若浏览器不能上传文件夹，可用 GitHub Desktop（见 https://docs.github.com/en/desktop ）克隆仓库、复制文件、Commit、Push。
4. 点击 Commit changes，确认默认分支为 main（否则修改指令链接）。打开 SKILL_INDEX.md 并点击任意技能链接检查正文。
5. ChatGPT 设置 → 个性化 → 自定义指令，复制 GLOBAL_CUSTOM_INSTRUCTIONS.txt（你的仓库地址已填入；如不同则替换）。若已设置相同规则，可保留并更新索引地址。
6. GitHub 若需要授权，在 ChatGPT 设置 → Plugins/应用中连接 GitHub，并授权对应仓库。公开仓库也可能通过网页访问，不保证每次均可读取。
7. 各课程分别建项目。项目指令会覆盖全局自定义指令，因此有专属项目指令时，把 PROJECT_INSTRUCTIONS.txt 中的调度规则合并进去一次。不要重复上传所有技能文件；若 GitHub 访问失败，可在相应项目上传本库的 Markdown 副本。

## 验收测试
- 普通新聊天仅上传单篇论文：应实际读取 paper-reading 和 academic-verification，按原文定位分析。
- 新课程项目上传相关多篇论文：应读取 literature-synthesis，并综合争议和证据而非仅逐篇摘要。
- 提出选题：应读取 research-brainstorming 等相关技能，区分候选创新与已核实结论。
- 非学术任务：不启动技能。模拟仓库不可访问：应明确说明未读取，而非编造调用。
- 通过工具调用记录、链接和实际输出核对，不以助手自称成功作为唯一依据。

## 限制
这是以 GitHub 为共享知识源、以自定义指令为触发机制的文本工作流，不是原生 Skills 安装。项目指令、工具权限、网络及上下文会影响执行，无法保证全局自动加载。官方项目规则：https://help.openai.com/en/articles/10169521-projects-in-chatgpt 。本包未替你创建或修改 GitHub 仓库，也未修改账户设置。
