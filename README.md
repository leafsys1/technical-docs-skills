# 中文专业技术文档技能

写作与审查技能当前版本为 **2.0.3**。AI 基础设施文档使用 11 类 V2.0 固定模板，默认生成 Markdown，也可交付 Word 或 HTML。先根据用户要作的判断选型，同一份性能记录可用于验收、知识问答或调优复盘。各类型的正文重点、底稿和填写案例见[模板目录](professional-technical-docs/references/document-types.md)。

## 技能

- [professional-technical-docs](professional-technical-docs/SKILL.md)：编写或实质改写技术文档，按任务读取写作规范、操作契约和文档类型参考资料。
- [technical-docs-review](technical-docs-review/SKILL.md)：审查事实、依赖、步骤、验收及恢复路径，按影响程度报告问题。

两个技能通过相对路径关联，建议一起安装。它们不保证实际环境已验证，也不代表通过厂商认证或 AI 检测。

## 安装

将仓库克隆到本地，然后从仓库根目录复制两个目录到 `~/.agents/skills/`：

```bash
mkdir -p "$HOME/.agents/skills"
cp -R professional-technical-docs technical-docs-review "$HOME/.agents/skills/"
```

如果目标目录已经存在，先检查已有内容，避免覆盖个人修改。支持该共享目录的客户端可在新会话中发现这些技能；具体加载行为取决于客户端配置。也可在请求中明确指定技能名称。

## 离线检查

在仓库根目录执行以下命令。将 06 换为实际类型编号，将路径换为成稿路径。固定大纲检查支持 Markdown、Word 和 HTML；检查 Markdown 需要 Python 包 `markdown-it-py`。各类可精简的缺项及写后复核要求见[缺项在成稿中的写法](professional-technical-docs/references/field-coverage.md)。

```bash
python3 professional-technical-docs/scripts/check_v2.py 06 path/to/report.md
python3 professional-technical-docs/scripts/check_manual.py path/to/manual.md --json
```

成稿包含实际 NPU 驱动或固件版本时，给每个值附原件行号或 JSON 字段，运行固定大纲检查时传入 `--evidence-root 原件目录`。镜像、软件包、补丁和运行记录的区别见[字段与原件的对应关系](professional-technical-docs/references/field-evidence.md)。

## 参考来源

整合方法、来源版本和适用边界见 [来源与整合说明](professional-technical-docs/references/sources.md)，上游署名和许可见 [来源声明](professional-technical-docs/references/source-notices.txt)。
