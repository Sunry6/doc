请读取当前 HTML 文件，完整理解它的 CSS 类、slide 结构和写作风格。

任务：在文件里第一个 `<!-- SLIDE -->` 注释之前，插入 Part 1 的完整内容。

---

### DFv2 背景信息（用于生成内容）

Dynamic Form V2 是基于 React Hook Form + Zod 开发的表单引擎。
核心思路：开发者写 schema，引擎自动生成表单。
架构分三层：

- Page 层：处理业务逻辑（submit、save、路由守卫等）
- useDynamicForm hook：连接 page 和表单引擎
- DynamicForm 组件：只处理表单内部逻辑，接收 schema

schema 是 JSON-like 配置，包含字段定义、校验规则、联动逻辑（expression、deps）、
布局（spacer、divider）等。业务逻辑不写进 schema。

---

### Part 1 需要的 slide（共 8 张左右）

1. Part 1 标题 slide（用 s-header 类）
   副标题：DFv2 是什么、为什么做、怎么设计的
2. 背景：旧方案的问题
   每个表单页面各写各的，逻辑重复、维护困难、没有标准
3. DFv2 一句话是什么
   schema 驱动的表单引擎，写配置就能出表单
4. 三层架构图（用 s-arch 类，已有 arch-box、arch-connector 等 CSS）
   Page → useDynamicForm → DynamicForm/schema
5. Schema 示例（用 code-block）
   展示一个包含字段定义、validation、expression 的简单 schema
6. DFv2 能做什么（核心能力列表）
   快速生成表单、联动逻辑、校验、布局控制
7. DFv2 不做什么（边界说清楚）
   业务逻辑、submit 逻辑、路由跳转——这些在 Page 层
8. 有了 DFv2 之后
   新页面接入时间缩短、代码更标准、可复用能力沉入 library

---

### 写作风格要求

- 和 Part 2、Part 3 完全一致：通俗、口语化，像开发者在给同事讲
- 不用"此外"、"值得注意"、"不仅如此"、"这一"、"首先其次最后"
- 可以用"我们当时"、"回头看"、"说实话"等第一人称
- code-block 里的代码要基于 RHF + Zod 的 schema 风格，与文件里现有代码保持一致

---

### 技术要求

- 只使用文件里已有的 CSS 类，不要新建任何 class
- slide-num 格式：$ X / [新总数]（新总数 = 30 + 实际新增数量）
- 插入位置：文件里 id="s1" 的 section 之前
- 每张 slide 加 `<!-- SLIDE N: 描述 -->` 注释，和现有格式一致
