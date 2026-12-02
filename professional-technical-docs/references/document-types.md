# V2.0 固定模板登记

采用用户 2026 年 12 月 2 日指定的《AI基础设施技术文档编写规范与11类固定模板》V2.0。配套《昇腾算力技术文档 11类完整填写样例》V2.0 用于参照填法。规范原件决定大纲和要素。例如，第 06 类第 3、4、5 章须写“执行结果”“性能与质量分析”“缺陷及未完成事项”。[规范原件](../assets/sources/v2/standard.docx) · [填写案例原件](../assets/sources/v2/examples.docx)

按文档要回答的问题选择同一行的底稿与案例。默认复制 Markdown 底稿。用户要求 Word 或 HTML 时，复制对应的原生底稿并在其中填写，也可从同一份填好的内容转换后复核。表格、标题和代码在三个格式中均应可编辑或检索。

| 编号与类型 | 必须回答的问题 | Markdown | Word | HTML | 填写参照 |
| --- | --- | --- | --- | --- | --- |
| 01 原理与架构说明 | 系统如何工作，组件为何这样组织？ | [MD](../assets/templates/v2/01.md) | [DOCX](../assets/templates/v2/01.docx) | [HTML](../assets/templates/v2/01.html) | [示例 01](v2/examples/01.md) |
| 02 技术方案与选型 | 要解决什么问题，为什么选择该方案？ | [MD](../assets/templates/v2/02.md) | [DOCX](../assets/templates/v2/02.docx) | [HTML](../assets/templates/v2/02.html) | [示例 02](v2/examples/02.md) |
| 03 部署与升级手册 | 在指定环境中如何安装、升级、检查和恢复？ | [MD](../assets/templates/v2/03.md) | [DOCX](../assets/templates/v2/03.docx) | [HTML](../assets/templates/v2/03.html) | [示例 03](v2/examples/03.md) |
| 04 接口与配置参考 | 每个接口或配置项是什么，怎样正确使用？ | [MD](../assets/templates/v2/04.md) | [DOCX](../assets/templates/v2/04.docx) | [HTML](../assets/templates/v2/04.html) | [示例 04](v2/examples/04.md) |
| 05 测试规程 | 应怎样测，什么结果才算通过？ | [MD](../assets/templates/v2/05.md) | [DOCX](../assets/templates/v2/05.docx) | [HTML](../assets/templates/v2/05.html) | [示例 05](v2/examples/05.md) |
| 06 测试报告 | 实际测了什么，结果支持什么判断？ | [MD](../assets/templates/v2/06.md) | [DOCX](../assets/templates/v2/06.docx) | [HTML](../assets/templates/v2/06.html) | [示例 06](v2/examples/06.md) |
| 07 运维操作规程 | 怎样完成一项可重复的维护作业？ | [MD](../assets/templates/v2/07.md) | [DOCX](../assets/templates/v2/07.docx) | [HTML](../assets/templates/v2/07.html) | [示例 07](v2/examples/07.md) |
| 08 故障排查与处置 | 出现什么问题，怎样定位、恢复和防止复发？ | [MD](../assets/templates/v2/08.md) | [DOCX](../assets/templates/v2/08.docx) | [HTML](../assets/templates/v2/08.html) | [示例 08](v2/examples/08.md) |
| 09 最佳实践指南 | 在什么场景下可以采用这套做法？ | [MD](../assets/templates/v2/09.md) | [DOCX](../assets/templates/v2/09.docx) | [HTML](../assets/templates/v2/09.html) | [示例 09](v2/examples/09.md) |
| 10 知识条目 | 一个明确问题的答案和适用条件是什么？ | [MD](../assets/templates/v2/10.md) | [DOCX](../assets/templates/v2/10.docx) | [HTML](../assets/templates/v2/10.html) | [示例 10](v2/examples/10.md) |
| 11 算力调优案例 | 为什么调、改了什么、为什么有效或无效？ | [MD](../assets/templates/v2/11.md) | [DOCX](../assets/templates/v2/11.docx) | [HTML](../assets/templates/v2/11.html) | [示例 11](v2/examples/11.md) |

## 填写顺序

1. 先读[通用规范](v2/common.md)、对应类型底稿及对应案例。独立成篇时填写表 0-2 和 0-3。汇编中共同项目、作者、日期可按规范在总说明统一填写，拆分时补回各篇首页。09 和 10 类在第 1 章之前还有本类信息表，须原位保留。
2. 将文档标题改为实际对象及任务。在原章节内逐项填写，保留章名、编号、层级、顺序、表号、表题、表头、固定字段及条件项。模板中的填写说明要落实为正文，例行数据可增行。第 10 类纯概念条目保留“4 操作与确认”，写明无需操作及理由，可省去空的操作表。按原件要求为每个用例、角色或轮次复制相应卡片。宽表如需拆分，保留同一主键、表号关联及全部字段。必要的细节在对应章内增加下级标题或附件。
3. 字段按原件状态填写。依照[缺项在成稿中的写法](field-coverage.md)合写同原因的辅助数据，条件表或整章确实不适用时在对应位置交代范围。未执行说明原因和补测安排，失败或中止保留现场和证据。保留固定章节。作为有效知识前执行[材料覆盖与知识准入](knowledge-intake.md)。
4. 第 11 类有 14 章、24 张本类表。表 11-12 按轮记录完整改动，第 9 章表 11-14 至 11-18 每轮成套重复，表 11-16 保留每次运行（含失败）。各轮和各次重复测试分别标识。正文保留关键环境、改动、性能与质量代价、决定和最终现场。按条件填写表 11-6、11-10、11-13。
5. 对同一最终文件执行[固定大纲校验](../scripts/check_v2.py)，再按[审查技能](../../technical-docs-review/SKILL.md)逐项复核字段、段落和证据。MD 检查渲染后的标题、表格、围栏和链接。Word 打开最终 DOCX 查看标题导航、分页及跨页表头。HTML 在浏览器检查标题层级、表列和代码显示。

样例集的项目过程、操作和性能数字均为教学构造，实际文档逐项使用项目原件。需要理解样例中的项目设定、统计或附件时，查阅[项目说明](v2/examples/context.md)、[附录 A](v2/examples/appendix-a.md)、[附录 B](v2/examples/appendix-b.md)和[附录 C](v2/examples/appendix-c.md)。

大纲校验使用 Python 3。检查 Markdown 需要 markdown-it-py（启用表格语法），检查 DOCX、HTML 只使用标准库。若解析器不可用，须按同一底稿逐项核对并记录核验方式。

两份用户原件以本技能内副本为准。维护者更新已确认版本时，可使用[资源生成脚本](../scripts/build_v2_assets.py)从新原件重建，再逐类型复核。运行该维护脚本需要 python-docx，日常写作直接使用已生成的底稿。
