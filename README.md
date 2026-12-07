# 中文论文写作 Skill

帮助 Codex 起草、梳理和修改中文论文，重点检查段落逻辑、证据与引用、方法表述和语言衔接。保留原有事实，不编造数据、文献或研究结论。

本仓库以 [Findddx/codex-cn-paper-skills](https://github.com/Findddx/codex-cn-paper-skills) 中的 `chinese-academic-writing-cn` 为基础，整理了独立安装方式、文档工具的使用条件及局部修改的范围。原作者与授权情况见 [来源与授权说明](LICENSE_STATUS.md)。

## 安装：把这段话发给 Codex

```text
请使用 skill-installer 安装中文论文写作 Skill：
仓库：https://github.com/wyfblues/chinese-academic-writing-skills
分支：chore/share-skills
路径：skills/chinese-academic-writing-cn

请把分支作为 --ref 参数传入，并先检查是否已有同名 Skill；不要直接覆盖现有版本。安装后确认 SKILL.md 和 references 内的两个参考文件齐全。
```

如果需要使用安装脚本，对应参数如下。脚本路径由本机 `skill-installer` 提供：

```text
--repo wyfblues/chinese-academic-writing-skills --ref chore/share-skills --path skills/chinese-academic-writing-cn
```

安装后可以在 Codex 中直接输入 `$chinese-academic-writing-cn` 并附上写作任务。若当前对话尚未识别新 Skill，可新开一条对话。不要只复制 `SKILL.md`，还需要保留同目录中的 `references`、`agents` 和来源说明。

## 需要安装哪些配套工具

| 需求 | 配套条件 |
| --- | --- |
| 修改文字、Markdown、段落逻辑和引用表述 | 本 Skill 即可；两个参考文件已包含在目录内 |
| 实际编辑 Word、调整目录和页码、核对分页 | 使用当前环境可用的文档 Skill 和文档处理工具 |
| 查证文献原文或出版信息 | 需要可访问的原文、检索工具或用户提供的材料；没有原文时不能声称已核实 |
| 多视角审阅 | 有子代理工具时可分工；没有时由主代理分轮检查 |

纯文字写作不需要额外配置模型 API、Python、Node.js 或浏览器自动化。文档处理工具可能有各自的运行要求，安装时再按对应说明检查。

若需要与原项目配套的 Word Skill，可让 Codex 从原作者仓库单独安装：

```text
请使用 skill-installer 从 Findddx/codex-cn-paper-skills 仓库的 main 分支安装 word-academic-docx-cn 目录。先检查已有同名 Skill，并确认本机能否实际编辑和渲染 Word。保留我已经安装的 chinese-academic-writing-cn，不要自动覆盖。
```

[Word Skill 原项目入口](https://github.com/Findddx/codex-cn-paper-skills/tree/main/word-academic-docx-cn)。本仓库没有复制该 Skill，也不会自动安装它。已有合适的文档能力时，无需重复安装。

## 使用示例

**梳理段落逻辑**

```text
请使用 $chinese-academic-writing-cn 改写下面这两段。
每段围绕一个问题展开，把主语、行为和目的说清楚，保留数据与引用编号。
只修改我提供的段落，不增加研究任务，也不要为了显得学术而堆叠术语。
[粘贴原文]
```

**整理文献综述**

```text
请使用 $chinese-academic-writing-cn，根据我提供的文献摘录整理研究现状。
按研究问题组织观点比较，说明研究之间的联系、差异和本文切入点。
只写材料支持的结论，来源不足的地方单独说明，不补造文献。
[粘贴文献摘录和现有段落]
```

**检查结果与建议是否对应**

```text
请使用 $chinese-academic-writing-cn，检查下面的结果分析与管理建议。
区分统计关联、案例中的过程和因果结论，核对每项建议是否有证据支持。
先列出必须修改的地方，再提供修订文字，不编写未经核实的成本、收益或实施效果。
[粘贴材料]
```

## 文件结构

```text
skills/chinese-academic-writing-cn/
├── SKILL.md
├── NOTICE.md
├── agents/openai.yaml
└── references/
    ├── codex-subagent-workflow.md
    └── style-and-acceptance-checklist.md
```

这个 Skill 提供写作与审阅规则。文献核验仍取决于可获得的原文，Word 排版验收仍取决于实际文件操作，不能仅凭文字润色宣称这些工作已经完成。
