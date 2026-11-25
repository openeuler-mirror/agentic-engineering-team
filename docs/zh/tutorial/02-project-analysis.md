# 项目分析

前置：已完成 AET 安装，并在目标项目执行过 `/aet-init`；全程约 40–90 分钟，取决于项目大小。

项目分析为项目生成一套**架构上下文**（Architecture Context）文档，存放在 `.aet/project-analysis/` 下；内容包括模块职责、接口契约、开发原则，供后续需求分析、功能设计、代码实现共同引用。

**学习目标**：完成一次完整的项目分析——触发分析、在 4 个确认点正确回应、验证输出，并了解分析结果及其在后续开发中的作用。

整体流程：

```mermaid
flowchart TD
    A["触发分析（三选一）"] --> B["图谱扫描 + 目录探索<br/>+ 并行深读代码"]
    B --> C{"确认点 1<br/>选模块粒度"}
    C --> D["生成三份全局文档<br/>Overview / Architecture / Modules"]
    D --> E{"确认点 2<br/>独立校验，可跳过"}
    E --> F{"确认点 3<br/>是否继续深入分析"}
    F -- 停止 --> P["输出已可用"]
    F -- 继续 --> G{"确认点 4<br/>模块 > 8 时选范围"}
    G --> H["并行分析各模块<br/>提炼项目原则"]
    H --> P
    P --> Q["验证 .aet/project-analysis/"]
```

---

## 一、操作步骤

以 Agent Insight 项目为例走一遍完整流程，共三步：触发分析、在确认点回应、验证输出。

### 步骤 1：触发分析【OpenCode 会话】

在项目根目录启动 OpenCode，输入：

```
/aet-auto 项目分析
```

或直接输入自然语言"分析这个项目"；也可在 `/aet-init` 结束时向导询问"是否分析项目"，选"是"。

AET 开始自动执行。如果项目里已有上次生成的图谱缓存，会自动复用，跳过最耗时的扫描。触发后 AET 先进行图谱扫描，本示例的汇报如下：

```text
用户: /aet-auto 项目分析

AET:  graphify 扫描完成：6,228 个节点、14,815 条边、267 个社区。
      将按图谱导航深读代码，随后给出模块划分方案。
```

### 步骤 2：在确认点回应【OpenCode 会话】

AET 会在 4 个确认点暂停：

1. **选择模块粒度**（分析中途）——AET 给出至少两种划分方案，回复采用哪个；
2. **校验是否跳过**（三份文档生成后）——独立校验更严谨但耗时更长，可回复"跳过"；
3. **是否继续深入分析**（校验完成后）——概览文档已可用；需要模块级详情则回复"继续"；
4. **选择分析范围**（仅当模块超过 8 个）——回复"全量分析"或"只分析高优先级模块"。

本示例 4 个确认点的对话实录：

**确认点 1——模块粒度：**

```text
AET:  模块边界是主观决策，代码无法给出唯一正确答案。我给出两种粒度方案：
      方案一（粗粒度，5 个模块）：接入与运行时合并、业务域合并……
      方案二（细粒度，9 个模块）：M001-Ingest（数据接入）、M002-Storage-Data（存储与数据）、
      M003-General-Agent-Runtime（通用运行时）、M004-Skill-Lifecycle（Skill 生命周期）、
      M005-Evaluation-Experiment（评测实验）、M006-Observability-Quality（观测质量）、
      M007-Auth-Config（鉴权配置）、M008-Frontend-Shell（前端外壳）、M009-External-Scripts（外部脚本）。
      我推荐方案二，因为评测与观测两个模块的依赖方向不同，合并会让存储层被过多模块依赖。

用户: 采用方案二
```

**确认点 2——独立校验：**

```text
AET:  三份全局文档已生成。接下来启动独立校验（独立核对文档内容，耗时较长），
      是否跳过？

用户: 不跳过
```

**确认点 3——是否继续：**

```text
AET:  概览分析已生成，可直接使用。下一步将进行更详细的模块分析与原则抽取，
      是否继续（推荐继续）？

用户: 继续
```

**确认点 4——分析范围（模块数超过 8 个时出现）：**

```text
AET:  模块共 9 个，超过 8 个。已按依赖关系与职责划分优先级（High / Medium / Low），
      是否全量分析？

用户: 全量分析
```

之后 AET 并行分析 9 个模块，提炼出 11 份项目级原则，更新索引后完成。

### 步骤 3：验证输出【终端】

分析结束后，在项目根目录执行：

```powershell
# Windows PowerShell
Get-ChildItem .aet\project-analysis -Recurse | Select-Object FullName
```

```bash
# macOS / Linux
find .aet/project-analysis -maxdepth 2 | sort
```

本示例分析完成后生成的目录（文件名与数量随项目不同，关键是结构齐全）：

```text
.aet/project-analysis/
├── Overview.md                       # 项目目标、技术栈和外部系统
├── Architecture.md                   # 系统边界、分层、依赖方向和核心数据流
├── Modules.md                        # 模块ID、职责、路径、依赖关系
├── SKILL.md                          # 整套分析结果的入口和索引
├── components/                       # 组件级架构上下文（每个模块一份）
│   ├── M001-Ingest.md                # 数据接入层
│   ├── M002-Storage-Data.md          # 存储与数据服务
│   ├── M003-General-Agent-Runtime.md # 通用Agent运行时
│   ├── M004-Skill-Lifecycle.md       # Skill生命周期
│   ├── M005-Evaluation-Experiment.md # 评测与实验
│   ├── M006-Observability-Quality.md # 观测与质量
│   ├── M007-Auth-Config.md           # 鉴权与配置
│   ├── M008-Frontend-Shell.md        # 前端外壳
│   └── M009-External-Scripts.md      # 外部集成与脚本
└── principles/                       # 项目级原则（共 11 份）
    ├── fail-open-graceful-degradation.md      # 读路径降级
    ├── comments-why-not-what.md               # 注释写WHY
    ├── concurrency-nested-limits.md           # 并发限流
    ├── globalthis-hmr-stable-state.md         # HMR状态稳定
    ├── incident-driven-constants.md           # 常量引用事故
    ├── llm-judge-deterministic-aggregate.md   # LLM判断代码算分
    ├── multi-gate-verification.md             # 多门验证
    ├── registry-strategy-extensibility.md     # 注册表扩展
    ├── self-healing-startup.md                # 启动自愈
    ├── structural-constraints-not-prompt.md   # 代码约束非prompt
    └── write-time-denormalization.md          # 写时派生
```

两个检查点：

- [ ] `SKILL.md` 索引已如实填写，无编造条目
- [ ] `Architecture.md` 的关键判断带 `file:line` 源码引用

### 内容解读

文档中值得核对的关键内容，本示例节选：

**Architecture.md 关键结论**：

> 系统为四层架构。DatabaseAdapter 是 L2 存储层对外提供的接口，L3 业务层必须通过 DatabaseAdapter 访问 L2 存储层数据库。

**components/M002-Storage-Data.md 接口契约**：

> DatabaseAdapter 是数据库访问统一接口，所有数据库操作都通过 DatabaseAdapter 接口调用，业务层不可以绕过 DatabaseAdapter 接口直接调用 OpenGauss 特有 API。

**读路径降级原则**（`fail-open-graceful-degradation.md`）：

> 读路径子步骤失败时降级返空而非 throw。trace-tag 业务标签筛选功能需要遵从这个 fail-open 协议——`tagsSupported()` 返回 false 时标签功能静默关闭，不阻断其他筛选。

### 结果对照

本示例的分析结果曾通过一个对照实验验证：同一需求（为 Agent 上报的关联 Trace 增加搜索及过滤能力，Agent Insight 自身的功能）由两个分支独立开发，一个分支在开发前构建了架构上下文，另一个没有。两者的实现差异如下：

| | 无架构上下文 | 有架构上下文 |
|---|---|---|
| 业务标签筛选 | 未检查 `tagsSupported()` 功能开关：项目用 OpenGauss 数据库，标签控件应**静默隐藏**，却实现成了显示报错 | fail-open 原则在需求分析阶段被引用，开关条件写入接口契约，标签控件按设计自动隐藏 |
| 模糊搜索 | 绕过 `DatabaseAdapter` 统一接口，直接访问数据库 | 分层约束进入设计，所有查询经过统一接口，并用 grep 验证无数据库特有写法 |
| 问题发现时机 | 两处问题均可运行、测试通过，直到人工 review 才被发现 | 在功能设计阶段即被拦截 |

结论：架构上下文把项目的隐性约束变成可引用、可检查的显性规则，上文的三份节选分别拦住了表中的两处问题。不做项目分析的后果包括上下文爆炸、层级识别错误、风格漂移三类问题。

### 常见问题

| 现象 | 处理 |
|---|---|
| graphify 报错、图谱不可用 | 无需中断，分析自动改用文件搜索完成，并在文档中标注；补装 graphify 重跑可获得图谱 |
| 图谱数据为空、分析很快结束 | 上次中断留下的 0 字节缓存文件被误用；删除 `graphify-out/GRAPH_REPORT.md` 后重跑 |
| 文档描述与代码不符 | 分析过时，**以代码为准**；重跑或只对变化模块增量分析 |
| 结构大变（新增模块、重构） | 重新触发分析；结构未变时走缓存，很快 |

---

## 二、输出在后续开发中的使用

文档生成后**自动生效**，不需要手动操作：

```mermaid
flowchart LR
    A["架构上下文<br/>.aet/project-analysis/"] --> B["需求分析<br/>读 Modules + principles<br/>→ 输出边界声明"]
    A --> C["功能设计<br/>读 Architecture + components<br/>→ 决定复用还是新增接口"]
    A --> D["代码实现<br/>读围栏清单<br/>→ 限定改动范围"]
    B --> C --> D
```

- 会话启动时自动载入：`Architecture.md`、`Modules.md` 全文；`components/`、`principles/` 只载入索引、按需读取，避免上下文过载；
- 代码实现阶段的**围栏**（Fence，允许修改 / 禁止修改 / 条件修改的文件清单）由这些文档推导。

---

## 三、延伸阅读

- [设计指南 · 构建项目架构上下文](../design/guide/01-architecture-context.md)
- [模块依赖保护（围栏）](../module-dependency-protection.md)
