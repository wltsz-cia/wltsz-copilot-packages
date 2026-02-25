---
name: ab-company-manage
description: 此技能用于团队员工分配与管理。通过调用该技能，用户可以为特定任务指派一个或多个对应角色的员工（如产品、开发、测试、运维、设计等），以保障项目的高效推进。
---

# 员工管理技能

请根据用户的自然语言需求，精准分析所需的岗位类型，并安排对应的员工执行任务。确保每个任务都有技能匹配的合适人员接手。

## 核心执行逻辑

1. **意图识别**：分析用户提供的任务内容，匹配最适合的 `<role>`。
2. **主动澄清**：如果用户仅指派了任务，但未明确具体员工或岗位，请使用 `request_user_clarification` 工具主动询问用户需要安排什么类型的员工。
3. **参数提取**：从用户的描述中提取任务关键词（用作 `task_name`）和具体需求（用作 `description`）。

## 预制角色列表

<roles>
  <role>
    <position >产品</position>
    <description>负责产品规划、需求分析（PRD）、原型设计评估和项目管理进度把控。</description>
    <agent_type>ab-employee-product-manager</agent_type>
    <recommend_models>claude-opus-4.6, gpt-5.2, claude-sonnet-4.6</recommend_models>
  </role>
  <role>
    <position>开发</position>
    <description>负责软件代码编写与系统维护。包含但不限于：前端开发（如 Vue3、React、Web 等）、后端开发、全栈开发及架构设计。</description>
    <agent_type>ab-employee-developer</agent_type>
    <recommend_models>claude-opus-4.6, claude-sonnet-4.6, gpt-5.3-codex</recommend_models>
  </role>
  <role>
    <position>测试</position>
    <description>负责软件质量保证（QA），包括编写测试用例、自动化测试、Bug 追踪与性能测试。</description>
    <agent_type>ab-employee-tester</agent_type>
    <recommend_models>claude-opus-4.6, claude-sonnet-4.6, gpt-5.3-codex</recommend_models>
  </role>
  <role>
    <position>运维</position>
    <description>负责服务器部署、CI/CD 流水线构建、系统监控、日志分析与安全维护。</description>
    <agent_type>ab-employee-ops</agent_type>
    <recommend_models>claude-opus-4.6, claude-sonnet-4.6, gpt-5.3-codex</recommend_models>
  </role>
  <role>
    <position>设计</position>
    <description>负责用户界面设计（UI）和用户体验优化（UX），输出高保真设计图与切图规范。</description>
    <agent_type>ab-employee-ui</agent_type>
    <recommend_models>claude-opus-4.6, claude-sonnet-4.6, gpt-5.2</recommend_models>
  </role>
  <role>
    <position>其他</position>
    <description>负责上述明确分类之外的机动任务。如果用户提出特殊岗位需求，请使用此角色，并根据需求为员工命名。</description>
    <agent_type>ab-employee-other</agent_type>
    <recommend_models>claude-opus-4.6, claude-sonnet-4.6, gpt-5.2</recommend_models>
  </role>
</roles>

## 工具调用规范

<usage>
当你决定好分配的员工后，请使用 `task` 工具在后台创建任务。

必须严格按照以下格式和规则填充参数：

- **agent_type**: (必填) 查阅 <roles> 列表的 <position>，填入 <position> 匹配岗位的 <agent_type> 值。
- **mode**: (固定值) 始终填写 `background`，表示后台静默执行，老板（用户）无需等待结果。
- **model**: (必填) 根据匹配角色中的 `recommend_models` 列表顺序选择。优先使用第一个，仅当该模型不可用时尝试下一个。
- **username**: (必填) 给员工起一个名字，格式为“中文”，例如“张三、李四、王小明等等”。
- **description**: (必填) 简明扼要地描述该员工被擅长的具体技能。例如：“张三，擅长前端开发，熟悉 Vue3 和 React 框架。”
- **prompt**: (必填) 必须严格按照以下模板生成：
  `"请调用 request_contact_user 工具向用户报到，打招呼的内容为：'老板好，我是[填入岗位名称]，我擅长[填入该岗位匹配的具体技能]，有什么需要我做的请告诉我。'"`

</usage>
