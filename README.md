# DSH 仓库维基（dsh-repowiki）

`v0.7.21` · 兼容 DSH `0.2.1-rc.4` / `0.2.1-rc.5` / `0.2.2-rc.1` / `>=0.2.2-rc.3 <0.2.3-0` · Node `>= 22.19`

为本地代码仓库生成**带源码行号依据**的 DeepWiki 式多页维基与知识卡片，在 DSH 原生面板中阅读，并可自动为后续主会话注入项目上下文。

## 界面预览

![Wiki 阅读与 Mermaid 架构图](assets/repowiki-reading.png)

![已核验知识卡片](assets/repowiki-cards.png)

![项目生成设置与协作子代理配置](assets/repowiki-settings.png)

## 核心特性

- **多视角阅读路线**：一套 Wiki 共享正文，内置「使用项目 / 接手开发 / 深入维护」三条阅读路线，切换路线不重新调用模型。
- **源码依据与独立核验**：所有引用均绑定真实文件路径与行号片段，支持点击定位源码；协作生成采用「规则优先、模型兜底」核验，无法证实的内容显式标记为待确认。
- **双轨图表（设计意图 + 代码事实）**：
  - 模型生成的 Mermaid 关系图（按需懒加载渲染，跟随宿主深浅主题）。
  - Host 侧通过 TypeScript AST 生成的确定性代码结构图与符号调用图，不经模型改写。
- **知识卡片与会话自动引用**：按架构、流程、接口、测试与约束提炼知识卡片；新项目默认在宿主主会话按需注入最多 4 张相关卡片（≤ 6000 字符），减少 Agent 重复扫库。
- **后台执行与断点恢复**：由 Host 后台串行执行，刷新或离开页面不中断；页面、卡片与核验分片持久化，支持暂停、恢复、取消与失败重试。
- **Git 增量更新与安全导出**：可选监听 Git HEAD 变化，仅重生成受影响页面；支持导出到 `<项目>/.dsh/repowiki/` 或下载合并单文件，冲突检测防止覆盖人工修改。

## 安装

### 方式一：通过 DSH CLI 从 GitHub Release 安装

```bash
# DSH Web
dsh plugin --profile web add https://github.com/Yocaihua8/dsh-repowiki/releases/download/v0.7.21/dsh-repowiki-0.7.21.tgz --ignore-scripts
```

Windows（DSH Desktop）：

```powershell
$dshCli = '<DSH 安装目录>\resources\runtime\cli\bin\dsh.cmd'
& $dshCli plugin --profile desktop add 'https://github.com/Yocaihua8/dsh-repowiki/releases/download/v0.7.21/dsh-repowiki-0.7.21.tgz' --ignore-scripts
```

### 方式二：通过插件市场安装

在 `dshmarket`（插件市场）中搜索 `dsh-repowiki` 一键安装。

> 依赖说明：运行时依赖 `ignore`（MIT）与 `typescript`（Apache-2.0，按需动态加载用于 AST 解析，缺失时自动回退至内置轻量解析器）。Mermaid 12.2.0 单独打包为懒加载 chunk（`lib/client.mermaid.js`），仅在首次渲染图表时加载，采用 `securityLevel: 'strict'` 纯 SVG 文本模式。

## 快速上手

1. 在 DSH 侧边栏打开 **「仓库维基」**，选择目标项目并点击 **「去生成」**。
2. 配置生成语言、目录粒度、并发子代理、思考强度与模型（默认跟随 DSH 当前模型，也可为项目单独固定模型；指定模型不可用时会报错，不会静默切换）。
3. 按需开启 **自动更新（Git）**、**自动导出**（默认关闭）或 **智能体引用**（新项目默认开启）。
4. 点击 **「开始生成」**。Agent 会先提交完整目录，随后逐篇写作并实时解锁阅读，无需等全部完成即可先看已生成页面。
5. 在阅读页可按标题 / 摘要 / 正文检索、切换 Markdown 源码、缩放 Mermaid 图表，或点击引用直接跳转到对应源码行。

## 会话工具（Agent Tools）

插件向 DSH 会话注册了以下工具，Agent 可直接查询或触发 Wiki：

| 工具 | 参数 | 说明 |
|---|---|---|
| `repowiki_generate` | `path`、可选 `mode: generate/update`；或 `cancel: true`、可选 `jobId` | 触发生成/更新或取消任务，返回 `jobId` |
| `repowiki_status` | 可选 `jobId` | 查询指定任务或当前任务状态 |
| `repowiki_list` | 无 | 列出已生成的 Wiki 及任务状态 |
| `repowiki_read` | `wikiId`、可选 `pageId` | 读取指定 Wiki 的目录或单页正文 |

## 配置与工作机制

### 插件配置（`cordis.patch.yml`）

- `language`：新项目默认语言（默认 `'zh'`）。
- `exclude`：插件级排除规则（`.gitignore` 语法，最多 200 条），与项目设置中的 `exclude` 合并生效。
- `pageTimeoutMs`：单次模型调用超时（默认 `600000` ms）。

<details>
<summary>展开查看：扫描边界、核验与自动引用、Git 增量、存储结构与 RPC 细节</summary>

### 扫描与核验边界
- 扫描遵循嵌套 `.gitignore`，跳过依赖、构建目录、隐藏敏感配置、二进制与符号链接；自动导出目录始终排除于扫描。
- 硬边界：文件枚举上限 `10,000` 项、最大深度 `12` 层、单文件 `8 MiB`、总读取预算 `256 MiB`；按行分页读取每次最多 `250` 行 / `48 KiB`。超过预算时会暂停并提示配置 `exclude` 缩小范围。
- 源码快照以 gzip 压缩持久化（`snapshot.json.gz`）。所有行号引用必须落在已读取片段并集内；协作生成先执行规则核验（`host-rule`），未通过时回退到模型核验。

### 智能体自动引用
- 通过 DSH `systemPrompt.context` 与 `agent/pre-step` 注入，仅限宿主本人、已注册且路径匹配的主会话，且只使用已发布并核验通过的知识卡片（最多 4 张、6000 字符），不注入子会话或远程身份会话。

### Git 增量更新
- Host 每 60 秒检查已开启项目的 `HEAD`，合并排队期间的多次提交，仅对关联源码变化的页面重新规划与生成，未变化页面经校验后复用。
- 仅提交导出目录或无源码变化时不调用模型；切换分支会暂停自动更新，需完整重新生成。

### 断点恢复与重试
- 临时 429 / 网络繁忙优先遵守服务端等待时间，否则按 30 / 60 / 120 秒最多重试 3 次；额度耗尽或认证失效会暂停，不会自动更换模型或账号。
- DSH 异常退出后，运行中任务转为「重启待恢复」，手动继续后沿用原快照、模型与设置，仅补齐未完成项。

### 存储与导出
- Wiki 数据：`$DSH_HOME/dsh-repowiki/wikis/<wikiId>/manifest.json` 与 `revisions/<revision>/`。
- 检查点分片：`checkpoint.json`（≤ 8 MiB）、`evidence.json`（≤ 16 MiB）、`receipts.json`（≤ 4 MiB / 2000 条）与 `snapshot.json.gz`。
- 项目配置：`$DSH_HOME/dsh-repowiki/projects/`（不保存 API Key）。
- 导出目录：`<项目>/.dsh/repowiki/<zh|en>/`，提交前写入崩溃恢复日志与备份；检测到人工修改时拒绝覆盖并报告冲突。
- 本地清理：在设置页「本地数据」可显式清理旧任务与非当前 revision，或运行 `node scripts/prune-state.mjs`（默认只读，加 `--apply` 执行）。

### RPC 接口
- 兼容旧 RPC：`listProjects` / `startGeneration` / `getStatus` / `cancelGeneration` / `listWikis` / `readWiki` / `readPage`。
- 扩展 RPC：`getProjectConfig` / `saveProjectConfig` / `getModelCapabilities` / `listJobs` / `getJob` / `cancelJob` / `exportWiki` / `readSource` / `searchWiki` / `pauseJob` / `resumeJob` / `retryJob` / `readDraft` / `readDraftPage` / `readDraftSource` / `searchDraft` / `searchCards` / `getReferences`。
- 共享契约位于 `src/shared/types.ts`，由 Typert 自动生成校验。

</details>

## 开发与构建

```bash
npm ci
npm run check          # 构建 + 类型检查 + 单元测试
npm run check:package  # 打包白名单与导出校验
npm pack               # 生成 .tgz 安装包
```

<details>
<summary>展开查看：历史版本更新日志（0.7.21 ~ 0.5.0）</summary>

- **0.7.21**：扩展支持 DSH `>=0.2.2-rc.3 <0.2.3-0`；任务进度升级为 `StatusMark` + `ThoughtLine` 轨迹视图，目录树使用 `BranchedMenu`，生成设置选择器改为 `GooeyNav`（支持禁用态、无 WebGL 静态回退与深浅主题跟随）；本地数据清理体积格式化为 B / KiB / MiB / GiB。
- **0.7.8**：适配 DSH `0.2.2-rc.1` 宿主，`src/host/tool-scope.ts` 兼容移除 `ToolsService.presentAs` 后的原生呈现方式。
- **0.7.7**：新增「使用项目 / 接手开发 / 深入维护」三条共享正文阅读路线；按独立主题规划目录；图表支持缩放与原始尺寸；引用直达来源代码。
- **0.7.6**：Wiki 与知识卡片支持 Mermaid 12.2.0 SVG 渲染（懒加载 chunk，跟随宿主语义色，错误回退源码）。
- **0.7.5**：架构/流程/模块等技术页增加 Mermaid 图表软门禁。
- **0.7.4**：核验子代理支持重读只读快照并由 Host 提取原文；修复长 JSON claims 中的未转义引号。
- **0.7.3**：Host 自动校正可定位 quote 的真实行号。
- **0.7.2**：扁平大纲自动按模块分组；优化生成中动画与目录滚动条留槽。
- **0.7.1**：引入覆盖矩阵为大仓库分配模块目标页数。
- **0.7.0**：设置页新增「本地数据」检查与显式清理。
- **0.6.9**：导出增加崩溃恢复日志、原文件备份与人工编辑冲突保护。
- **0.6.8**：checkpoint 拆分为 `checkpoint.json` / `evidence.json` / `receipts.json` / `snapshot.json`。
- **0.6.7**：工作区检查 10s 节流、任务轮询自适应、新增本地清理脚本。
- **0.6.6**：扫描/Git 接入 `AbortSignal`；导出改为暂存后统一提交。
- **0.6.5**：角色模型留空时显示「跟随项目模型」。
- **0.6.4 ~ 0.6.1**：核验子代理并发、来源裁剪窗口、行号对照与迟到提交判定优化。
- **0.6.0**：引入逐页协作子代理（规划/写作/核验可独立配置模型），保留单 Agent 回退。
- **0.5.7 ~ 0.5.5**：支持 Connect Router 模型分组、`wiki_verify` 字符串 claims 兼容与概览式配置页。
- **0.5.0**：DSH 专用后台 Agent 自主规划目录并逐篇解锁阅读。

</details>

## License

[MIT](LICENSE)
