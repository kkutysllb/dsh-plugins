# dsh-plugins

个人维护的 dsh（deepseek-harness）插件集合。monorepo 布局：一个子目录 =
一个独立可安装的 dsh bundle 包。

全部成员插件均为**独立仓的分发镜像**：开发真源在 kkutysllb 下各自独立仓
（个别真源仓与镜像目录不同名，在清单内注明），由真源仓的
`scripts/sync-to-dsh-plugins.mjs` 单向同步落盘（`--check` 对账断言）。
本仓库只做镜像收纳与一键安装源，不做开发修改。

## 铁律：插件变更必须同步 README

**任何成员插件的新增、升级、删除，必须先同步更新本 README（「插件清单」
及受影响的说明），并把 README.md 与插件变更放进同一次提交，然后才能
commit。**

本仓以 pre-commit 钩子对违规提交硬性拦截：

- 插件子目录（`dsh-*/`）有 staged 变更而 `README.md` 未一并 staged →
  拒绝提交；
- 顶层出现 README 未登记的 `dsh-*` 插件目录 → 拒绝提交。

克隆本仓后执行一次以下命令启用门禁：

```sh
git config core.hooksPath hooks
```

## 插件清单

### 工作台 / 面板

| 插件 | 说明 |
|---|---|
| [dsh-coding-sidebar](./dsh-coding-sidebar) | 侧边栏工作台自立包（fork 自 DSH-better-sidebar 0.17.2，底面板移除）：文件树 / CM6 编辑器 / 图片·MD 预览 / 子代理，服务化扩展点；包型产物（lib/），KCoder 预置牵引依赖树。v1.0.40：**做减法**——移除「智能体团队」与「侧边对话」两个页签（使用率低、维护面大；服务端路由/客户端视图/类型/测试整线删除，历史 `Side:` 子会话数据不受影响，旧布局残留页签渲染 OrphanedTab 空态关掉即可），并移除「按功能启停」开关（`tabsEnabled`/`viewersEnabled` 字段与全部禁用前置检查删除，页签与文件查看器全部内置开启，设置卡片只剩参数入口，偏好字段 26→24，旧键不再被读、无需迁移）。v1.0.39：**变更审查手势认领进自家侧边栏**——上游交付物卡的「查看变更」把 `dsh-resource://changes-review/session/<id>/<seq>/<turn>` 交给**原生右栏**，而原生右栏面板是 KCoder 有意压制的（产品铁律 1），用户点交付物文件只得到一条空白列、文件从不出现；现由插件认领该地址族（新增零依赖 `src/client/review-address.ts` 解析地址语法 + 从宿主变更摘要挑文件，下标越界退回首文件），打开的文件进自家编辑器，与内建审查页签「检视」按钮同一落点。v1.0.38：页签标题 i18n 修复——新会话种子的「文件」页签与旧 explorer→editor 迁移路径写死字面量 `Files` 绕过 `t('files')`，且标题随 localStorage 持久化，故切语言 / 重渲染都无法自愈（本版一并加一次性自愈迁移 + 无路径文件窗口纳入去重） |
| [dsh-file-review-kcoder](./dsh-file-review-kcoder) | 改动审查（血缘 left0ver/dsh-file-review，MIT 署名保留，完全自立维护）：行级红绿 diff + undo 审查 agent 产物，chat turn-tail 行 + coding-sidebar 标签页；tsdown 构建型，lib 产物随仓提交 |
| [dsh-git-panel](./dsh-git-panel)（npm: @kkutysllb/dsh-git-panel） | 独立 git 工作区浮动面板：变更统计 + Codex 风格环境信息区（变更文件列表 / 工作位置·worktree 切换 / 分支选择器 / 提交或推送 / 比较分支外链）+ 任务计划列表（**递归**扫任意层级的 `plans/` · `.plans/` · `plan.md`）。v1.1.0：dsh 0.2.x 适配——开关按钮锚点链（会话头 corner 优先，原生壳终于有入口；无会话头回落桌面壳标题栏带，不再压住原生「编辑器选择 / SSH」按钮）；当前会话三级来源（列表 `current` → 会话行 `aria-selected` → `localStorage` 选择持久值）修掉面板恒「等待工作区」；与原生右侧栏**互斥让位**（`ctx.sidebarRight` 双向开合 + 履约义务，服务缺席时按 `[data-rightbar-col]` 轨道宽度几何互避）；manifest 补 `manifestVersion` / `engines.dsh` / `peerDependencies`（`>=0.1.6-alpha.2 <1.0.0`）。v1.1.1：**任务计划点击 → 原生右栏文档预览**（`ctx.sidebarRight.openResource('dsh-resource://file/…')`，会话内走 session 域、区外走 absolute 域；原生服务缺席回落 better-sidebar editor tab，两者都无才走系统默认应用），不再把用户弹出 dsh 界面 |
| [dsh-stats-panel](./dsh-stats-panel) | 会话统计图表面板：hover 输入框下方 StatsLine 缩略条 → 底部弹出自绘图表（轮/步、首 token 平均、解码速度、LLM/工具调用耗时、Token 用量、缓存命中率环），zh/en 双时长格式解析 |
| [dsh-terminal](./dsh-terminal)（npm: @kkutysllb/dsh-terminal） | 嵌入式终端面板：node-pty 多标签 shell、按工作区分桶、xterm.js UI，dsh web 页底部 dock（替代已退役的 Electron 宿主终端）。v1.3.0：标签前置终端图标；header 右侧显示当前活动标签**真实使用**的 shell 短名（取服务端 `shellDisplayName`，即 `$SHELL` → passwd → bash 兜底链的实际落点，客户端不按平台猜）；修复「边框痕迹粗糙」——上缘拖条由 4px 实心填色改为常态隐形/悬停胶囊，面板加 1px 上分隔线 + 10px 上圆角 + 向上投影，分隔色走 `color-mix` 从既有 token 现算（旧版硬编码 `rgba(0,0,0,.10)` 在暗色下脏成灰线）；顺带修复依赖降级卡暗色主题下不调 `applyPalette` 而呈白板；顺带修复暗色主题下终端右缘一条 15px 白杠（`vendor/xterm.css` 的 `.xterm-viewport{overflow-y:scroll}` 恒定占位，而该 xterm.css 是裁剪版、不含滚动条配色 ⇒ 默认滚动条露出；现按亮暗主题给细滚动条，track 透明露终端底色）。v1.2.2：dsh 兼容门上界 `<0.2.0` → `<1.0.0`——上游 0.2.1-alpha.1 下 app-boot 闸门静默跳过整个 bundle（终端整块消失无报错）的修复 |

| [dsh-kylin-toon](./dsh-kylin-toon)（npm: dsh-kylin-toon） | KToon 创作台 0.1.1：小说 / 短剧漫剧 / 互动游戏 / 视频解说四个本地文件工作台。小说含章节蓝图→草稿→审稿→定稿、章节预览/筛选、行内修改意见与划词修改；短剧含 `MOTION.md` 契约、分镜质检、版本快照、节奏配方、模板包、复刻计划，以及 Hyperframes HTML 工程与官方 Studio（反代中文界面、仅引擎 Browser 打开、移除桌面版入口）；互动游戏八阶段证据轨、PRODUCT_BRIEF 表单、概念三选一、构建快照、盲玩隔离与画布；视频解说原片/解说稿工作台。短剧新集默认 Hyperframes HTML→MP4，旧 `toon_assemble` 仅兼容旧媒体工程；非标准工程也会显示本集文档与素材（基准帧/定妆/实拍视频），素材图片/视频支持弹窗预览（Portal 到 body，覆盖宿主输入框）；依赖 `hyperframes@^0.9.81`（Apache-2.0）。 |

### 技能 / 内容生成

| 插件 | 说明 |
|---|---|
| [dsh-skills-bundle](./dsh-skills-bundle) | 方法论技能包（适配自 KSkills，dsh 兼容清洗后物化；QiLin 双通道）。两批技能：core 31 项激活即注册；optional 55 项（含 10 项科研与 5 项实用技能）随包**默认不注册**、零目录税。**v1.1.0**：设置页新增「可选技能」分区（settings.section 插槽开关卡片，即时生效无需重启）+ 宿主 fenced API `/kcoder-skills/api`（Host 回环 fence）+ 启用集持久化 `$QILIN_HOME/kcoder-skills.json`（0600，重启恢复）；**v1.1.1**：状态目录改随 `DSH_HOME`（缺省 `~/.kcoder`），旧 `~/.qilin` 状态自动迁移；client 零构建（animations 同款 ModuleLoader 形态）；smoke 22 项 + selftest 17 项；**v1.1.2**：设置页双语改由宿主 locale 偏好驱动——client 接入宿主 locale 服务（inject 与元数据补 `@deepseek-ai/dsh-client-locale`，`ctx.locale` 注册 kcoderSkills 字典并绑定译函，nav label 改 thunk 随语言切换），老引擎保持 navigator 兜底；随 1.1.1 真源补账修正 selftest home 隔离；**v1.2.0**：退役 optional 批 Office 四技能（docx/pptx/xlsx/pdf，宿主 office 套件承接同类能力，去掉包内 OOXML schemas 大头载荷）——optional 批 40→36，已启用残留名被 manifest 白名单静默过滤；**v1.2.1**：修复 6 处 SKILL.md 断链（webapp-testing scripts/examples、TDD testing-anti-patterns、SDD 三个派单模板、requesting-code-review code-reviewer、internal-comms examples 补为自写等价载荷；project-delivery-workflow 断链技能名改在库技能），smoke 新增相对引用存在性检查（递归全 SKILL.md，六类引用形态+语法样例豁免）；**v1.3.0**：技能内容大版本——流程方法论批按上游 obra/superpowers v6.2–v7.0.1 重写（brainstorming/writing-plans/executing-plans/SDD/TDD/requesting/finishing；SDD 拆 references/ 抗 compaction、5 轮熔断、计划作用域工作区；TDD 改 writing-good-tests 正面清单）；microsoft-foundry 整目录替换为 microsoft/azure-skills 官方 1.2.31（MIT，164→220 文件，新增 toolbox/voice/harness/insights/validate）；新增 optional **skill-authoring**（36→37）；21 技能去宿主残留（TodoWrite/Task tool/Qiongqi/OClaw/superpowers 路径/Claude 措辞），webapp-testing 改条件等待；**v1.3.1**：修补（executing-plans 描述对齐内联执行、plans 命名规则统一、frontend 两技能边界收敛、smoke 新增 Agent Skills 规范断言、webapp-testing 补浏览器 MCP 段、doc-coauthoring 拆分 references/）+ 新增 optional 技能 **dsh-plugin-authoring**（宿主插件创作全链路：SKILL.md 12KB + references/ 五件，含 error-map / plugin-skeletons / package-contract / quality-gates / data-plane-and-state）/ **mcp-server-authoring** / **agent-system-design**（37→40）；**v1.3.2**：从 QiLin @qilin-agent/skill-research 3.1.12 引入 10 个科研 optional 技能（scientific-research / research-writing / literature-review / academic-paper-review / experiment-design / statistical-analysis / scientific-figures / citation-audit / deep-research / grant-writing；optional 40→50），补 DSH optional 启用提示与 THIRD_PARTY_NOTICES.md；**v1.3.3**：修复热更新/重装报 `webserver: duplicate prefix route`（Cordis 将 function apply 当构造器调用，cleanup 返回值未被收集）——改用 `ctx.effect` 托管技能与 `/kcoder-skills/api` 路由清理；selftest 模拟构造器语义并新增卸载清空断言，smoke 增至 25 项；**v1.4.0**：技能内容升级——core `debug` 整合系统化调试流程与 5 个参考文件，14 项核心技能补齐工作流/模板/检查清单；新增 optional 5 项实用技能（chart-visualization / remotion-best-practices / vercel-react-best-practices / theme-factory / consulting-analysis，optional 50→55）；科研 10 项 optional 随包交付 |
| [dsh-skills-stock](./dsh-skills-stock) | A 股量化投研技能包（适配自 KStock 2.0 桌面端精选技能体系）：41 个技能（个股研究 / 选股与策略 / **场景编排** / 品种专项 / 市场全景 / 数据查询 / 图表呈现）注册为 runtime skill；策略库·因子库·选股库·**报告库**四库工作区（18 个 agent 工具，report_archive 支持 content_path 文件通道）+ 侧边栏「投研工作台」四 tab + 设置页数据源凭据配置（**多数技能需配置 Tushare Token 与问财 API Key**，纯计算类技能免密钥）。v1.3.0 补丁：修复库工具成功输出模型不可见的接口缺陷（render 需 ContentBlock 部件形状 + lossless 返回）；通告新增探测资产纪律（连通性验证走只读工具）。**v1.3.1**：上述修复正式发版 |
| [dsh-super-ppts](./dsh-super-ppts) | 演示文稿超级插件 2.0.0（破坏性 UI/工作流）：流水线（Job）成为唯一制作模型——一个工作区（Jobs + 历史任务）、一个「新建制作」、一个 Job 详情（阶段轨/六闸门/工单/QC/产物/模板契约）；完整 Brief 创建 + 素材上传 + 模型选择（engine modelDirectories，派单时应用）；G0/G1 自动派规划/生成工单，G2/G3 自动 QC，G4/G5 驳回填写原因后自动生成修改工单并派给 Agent，新 revision 重置 G3–G5；模板契约严格门（ppts_contract + 按 sp:<role> 的 conformance checker），内置模板跳过 .pptx 契约、用户模板强校验；历史任务只读 + 删除；ppts_job 工单桥。三交付线（PPTX/HTML 8 形态/参考图重建）与 16 内置模板不变。 |
| [dsh-animations](./dsh-animations) | 动效技能包：8 个 HTML 动画技能（PPT 翻页 / 流程图 / 协议可视化 / 架构图 / 学霸笔记 / 卡片剧场 / 视频分镜 / 手机 UI）注册为 runtime skill，由 Agent 在会话中后台调用，案例画廊随 docs/ 分发。**v2.0.0（破坏性）**：整块退役 client 半边——左侧栏「动效技能库」工作台（图标入口 + 主面板 + 工作区菜单 + 一键投递会话 + 会话桥 v4）与 4 条 `@deepseek-ai/dsh-client-*` peer 全部移除，收敛为纯 host 插件；`entry.js` / 8 技能 / 能力通告（order 207）零改动。上一版 v1.2.4：dsh 兼容门上界 `<0.2.0` → `<1.0.0` |
| [dsh-video-generator](./dsh-video-generator)（npm: dsh-video-generator） | 短视频/AI 短剧/漫剧生成管线：三段交接（story→script→storyboard）+ 评审重拍闭环（抽帧评分，≤2 自动重拍）+ gate 三态真实现（vgen_provide 产物注入）+ 设置页双 tab（工坊产物预览 / 通道三要素自配官方中转皆可）+ 竖屏 9:16 成片 mp4+SRT（云 TTS 配音 / crop 消黑边）+ 「漫剧导演」预设（疗愈绘本题材包）。**v2.2.0**：本地画布工作室接入——新增 **comfy-studio 协议族 + studio-local 本地通道**，零通道配置调用本机 dsh-short-video-studio 出图/出片（image.master / image.shot / video 三槽可绑，能力位只多 tier = fast|balanced|quality）；适配器走工作室 `_internals.runRender` / `importManualImage` 并做形状守卫（**缺失即明确报错，不静默降级**）；本地零成本（estimate=0，vgen_generate 与 vgen_review 同口径）、`file://` 交付（saveUrl 本地拷贝；路径归一含 Windows 标准形态与裸 `%` 兜底）；vgen_review 重拍路径接通本地视频槽；客户端加「本地」徽标 / 隐藏凭证 / 一键添加 + 探测 ComfyUI / 槽位档位下拉；**目标环境 N 卡 + Windows**（macOS/MPS 上 fp8 不可执行的取证写进发版说明）；368/368；
| [dsh-kylin-images](./dsh-kylin-images)（npm: dsh-kylin-images） | 麒麟（QiLin）/ DSH 双通道图像创作插件 0.1.3：Prompt-as-Code 提示词编译器（ImagePrompt v1 确定性编译；上游 awesome-gpt-image-2 样式库 22 模板 / 19 风格 / 541 案例 vendored + upstream.lock 对账防漂移）+ 出图执行器（mock / openai-images / openai-responses / task-images 四适配器，三层报价 + 未知价先确认 + 结果缓存 + 逐次记账）+ 知识漫画管线（文字锁 / 风格锁 / 图像锁三锁，img_comic open→plan→sheet→render→assemble，真机 3 页漫画中文对白逐字正确、跨页角色一致）+ 设置页唯一菜单「图像工坊」（页内「视觉模型」配置 /「漫画项目」产物两页签）（API Key 只存本机 0600、界面脱敏；通道原地编辑、Key 留空沿用）+ 六个 img_* 工具。真机中转踩坑驱动的可靠性：零成本端点可达性探测（哨兵模型必然失败、不出图不计费）、网关 HTML 403 归 ENDPOINT_BLOCKED 不再误报 Key 无效、openai-images↔openai-responses 端点自动回退（探测可达才回退、无双重计费、可关）；v0.1.2：设置页双语改由宿主 locale 偏好驱动——client.js 接入宿主 locale 服务（inject 声明 locale + ctx.locale 注册 kylinImages 摊平字典 + bind 绑定译函），账户菜单切语言即时生效，无 locale 面的老引擎保持 navigator 兜底；v0.1.3：**设置页合并为唯一菜单**——一个插件只注册一个 settings.section（原「视觉模型」「图像工坊」两个菜单项、两个图标 → 一页两页签），导航字形标记收敛为一个（data-kimg-nav-images），隐藏壳层字形改为「标记行内全部 svg/img 一律隐藏」，避免新引擎壳层字形与自定义字形叠成两个图标；插件详情页配置卡不变 |

### kylin 智能基座

| 插件 | 说明 |
|---|---|
| [dsh-kylin-memory](./dsh-kylin-memory)（npm: dsh-kylin-memory） | 会话记忆知识图谱（SQLite）：turn 级记忆导航 / 跨会话召回 / PageRank 与社区发现 / 向量检索 + FTS5；记忆全生命周期管理（失效 / 作用域 / 实体归一化 / 审计）；v0.2.3：**插件详情页设置卡按宿主设计语言重做**——自带 km- 样式表逐条复用宿主 settings-form CSS（同度量 / 同 --dsw-* 令牌带字面量兜底、标签行→整行输入框→下方说明→细分割线→唯一保存按钮、760px 列宽），client 模块面收窄至 react 不再依赖宿主 UI 原语；v0.2.2：设置卡自取 configForms 表单——修复 bundle 配置卡「该插件当前未加载，暂时无法配置」（引擎页面从不给 bundle 卡传 form）；v0.2.1：表面压缩改阈值触发批量归档（archiveThresholdTokens，缺省 80000）——修复逐轮滚动归档每轮改写表面头部打穿 provider 前缀缓存；v0.2.0：**适配麒麟引擎新版本（QiLin 3.0.11）**——插件详情页设置卡改按 QiLin `plugins.bundle.config` / `PluginConfigViewProps` 契约渲染（breaking：移除 DSH 时代 settings 原语依赖，该原语在 QiLin 已不存在，v0.1.3 客户端半边在真机加载失败），四参数 volatile live-edit 与覆盖层语义不变；v0.1.3：插件详情页设置表单——保留轮数/维护节奏/召回上限/语义阈值四个参数 volatile live-edit，免重启生效 |
| [dsh-kylin-pet](./dsh-kylin-pet)（npm: dsh-kylin-pet） | 麒麟仔 vs 鲸鱼娘 —— 双宠同台桌宠 0.1.1：**会话跟随**（api-session/activity 立焦点，诱因带来源会话并由 host 侧过滤——子代理与后台会话不再惊动桌宠，首条用户消息前兼容旧行为）+ **任务跟随**（todo_write 签名去重三态与后台任务 registered/settled → 「接活了 / 3/7 / 收工！」气泡）+ **设置页**（settings.section 槽位：体型/位置/余额播报，PUT /config 白名单整形 400 带人话，覆盖层 cast 整表按 id 补全原子落盘）+ 表情包气泡（/memes/&lt;id&gt;/index.json 清单，缺席回退文字）+ turn-ok/fail 出气泡 + contest 胜负/合演独占/插播治理/bond 幂等与 reset 收敛六处修复；v0.1.0 基面：双缓冲透明视频桌宠（位移权威世界 / 拖拽点击手势 / 点击反应池不连播）+ 关系账本跨会话（host 独占写 / 原子落盘）+ 合演剧本 8 个（声明式编排 + 原创文案，心智效用打分 / 导演四阶段仲裁）+ 执行期活动面（按工具类别冒「在翻文件 / 在跑命令」气泡，host 侧合并防刷屏）+ 余额联合类型诚实降级 + 舞台挂宿主槽位 shell.overlay（inject: slots，禁用即卸载无孤儿 DOM）；clean-room 原创实现，零上游代码/素材/文案 |
| [dsh-kylin-vibe](./dsh-kylin-vibe)（npm: dsh-kylin-vibe） | GraphRAG 知识库：把显式授权的本地语料增量索引成知识图谱（实体-关系-社区），以 agent 工具暴露供模型做关系性/全局性推理检索；抽取流护栏（LLM 流超时熔断）+ 证据审查更正闭环（滑选驱动）+ 知识库管理面（文本入库 / 目录导入 / 来源管理表·停用·删除 / 变更同步 / 召回测试）+ 浏览页双列布局（全量图谱视图：世界坐标力导向·枢纽标签·类型过滤·搜索定位·节点详情卡 + 可拖拽分栏）+ 二进制文档与图片多模态抽取（DOCX/PPTX/XLSX/PDF/图片）+ 抽取模型跟随会话（建库选定即生效，无需手改插件配置）+ global 模式 LLM 分批打分 + local 排序重做（种子秩加权+凸组合，MRR 达结构上限 97.4%）+ 0207 契约补齐（健康度灯/dry-run 预估卡/KB 遗忘/隔离区重放/社区列表/点击边看原文/审查排除过滤/cwd 自动选库）+ 薄 d.ts 类型面 + **v0.1.5 热安装修复**（RPC 通道改为「路由无条件注册 + provider 每次请求惰性解析」，插件管理安装/更新后无需重启宿主；此前装完插件面板一直报 transport failure … HTTP 405）+ **v0.1.6 DSH 0.2.2 兼容**（上游删除 `AgentRegistry.roots()`，注册表读取改为 roots()→list()→空表降级，激活期不再抛错；DSH 0.2.2-rc.3 安装/启动恢复正常）+ **v0.1.7 审批门修复**（非交互/完全权限会话里 `graphrag_index` 误拒：never 会话自动拒绝不再冒充"用户拒绝"而是给出可操作出路 + `mutatingApproval` 预授权配置；「完全权限」预设 = sandbox full + approval never 两旋钮同写，沙箱放开时审批门放行——修复"权限越宽越严"的语义倒挂）+ **v0.1.8 动态知识库目录**（系统公告每个模型步动态注入现有知识库名单、说明、授权范围与索引状态，标注当前工作区默认命中/唯一库，建库/改名/改范围/删除下一步生效；有界注入并提示 `graphrag_status` 查全量） |
| [dsh-kylin-automation](./dsh-kylin-automation)（npm: dsh-kylin-automation） | 定时任务：可复用、可边界化的编码任务按一次性 / 固定间隔 / 每天 / 每周计划投递到全新根 Agent 会话独立执行；Web 侧边栏独立页面与 Agent 工具双入口管理，运行历史持久可审计 |
| [dsh-kylin-ksrw](./dsh-kylin-ksrw) | KSRW 科研工作台 0.1.0（第三方插件形态：无桌面壳、账户交给引擎、**引擎右栏页签入口**）：idea → 选题 → 开题 → 文献 → 实验 → 论文/专利 全流程插件 bundle；工作台作为引擎右栏标签条里的一个 tab（不占主区，可拖宽/全屏），项目预览直接复用引擎右栏文档预览；七工位 agent 工具（context/propose/gate/handoff/evidence/experiment/figure/compile/reading/knowledge/archive）+ 宿主侧会话自动归档兜底；项目目录即项目，阶段闸门与交接单由领域内核裁决；随包 7 份预设。依赖 `@ksrw/*` 0.1.0（随主仓发布） |

### 远程运维

| 插件 | 说明 |
|---|---|
| [dsh-ssh-remote](./dsh-ssh-remote)（npm: dsh-ssh-remote） | SSH 远程运维/开发工具套件（真源仓为 dsh-kylin-ssh-tunnel）：11 个工具（run/read/write/edit/glob/grep/push/pull/hosts/status/target）+ ControlMaster 连接层（失败快返回、ControlPersist daemon 化语义正确处理）+ 三种登录方式（key / agent / 密码——AES-256-GCM 加密凭据库 + SSH_ASKPASS 助手，自管密钥；2FA 不支持）+ 远程目标绑定（本地工作区 ↔ 远程目录：browse 逐层列举 / ssh_target 切换 / 默认 cwd / 系统提示实时注入）+ 设置页（DSH 原生配方：测试连接 / 设为目标 / ★ 当前目标徽章）+ 远端执行世界引导（provision 脚本与 API）。v0.1.4：dsh 兼容门上界 `<0.2.0` → `<1.0.0`——上游 0.2.1-alpha.1 下 app-boot 闸门静默跳过整个 bundle 的修复（与 dsh-terminal v1.2.2 同因）。v0.1.5：`ssh_edit` 调用方 token（`sha256`，取自 `ssh_read`）落地——防冲突承诺与实现对齐（不符即 `stale-edit` 且**不发关键段**），并修 `ssh_read` 输出截断 12 位导致 token 拿不到的硬伤；建连瞬时拒绝自动重试（默认 3 次、退避 2s→8s；认证类失败不重试）；v0.1.6：修 browse 读错 Runner 字段（stdout）导致远程目录永远不可读；v0.1.7：修 SSH 胶囊面板 ✕ 点击冒泡回 chip 关不掉（stopPropagation + 面板守卫） |

## 安装

pnpm 的 `github:` 说明符只认仓库根为包边界，子目录插件用路径安装：

```sh
git clone git@github.com:kkutysllb/dsh-plugins.git
dsh plugin --profile web add ./dsh-plugins/dsh-git-panel
```

或发布到 npm 后按包名安装（`dsh plugin --profile web add dsh-git-panel`）。
安装后重启 dsh 生效。

> 带运行时依赖的插件（如 `dsh-kylin-vibe` 依赖 zod/fflate/unpdf，`dsh-kylin-toon` 依赖 hyperframes）请用 `file:` 前缀
> 指路径：`dsh plugin --profile web add file:./dsh-plugins/dsh-kylin-vibe`。pnpm 会把裸目录
> 当 `link:`，只建符号链接、不装依赖，运行时会 `Cannot find package 'zod'`；`file:` 才会
> 按本地包安装依赖（已实测 0.1.6 可正常激活）。

## 开发约定

- **铁律**：成员插件变更（新增 / 升级 / 删除）必须先同步本 README 再提交，
  由 `hooks/pre-commit` 钩子硬性拦截（见上文「铁律」一节；克隆后执行
  `git config core.hooksPath hooks` 启用）。
- 每个插件目录自包含：`package.json`（含 `dsh.bundle` / `dsh.client`
  manifest）、`cordis.patch.yml`、server 入口（`entry.js`）或包型产物
  （`lib/`）、client 交付物（`client.js`）、README、tests、LICENSE。
- 零构建链插件直接提交产物（`files` 白名单覆盖产物），安装无需 `prepare`
  授权，也不会落入 git 源空壳坑。
- 写操作 RPC 必须沿用安全边界：isTrusted（loopback + trustedHosts）、
  POST-only、JSON body、execFile 无 shell 拼接、参数基础校验。
- **自研包真源在各自独立仓**（2026-09-01 迁址）：改插件先改独立仓 →
  commit + 发 npm → 跑该仓 `scripts/sync-to-dsh-plugins.mjs` 镜像到本仓 →
  同步更新本 README → 提交推送。本仓不再承载自研包的开发修改。
- 三级分发链：独立仓（真源）→ 本仓（镜像收纳）→ KCoder 仓 `bundle/`
  （随包分发的同步副本，由 KCoder 侧 `scripts/sync-bundles.mjs` 单向
  同步，支持 `--check` 对账断言；发版对账不通过会硬拦）。
- KCoder 侧消费入口：开发态 `PROJECT_ROOT/bundle/<dir>`，打包态
  `resources/<dir>`（electron-builder extraResources），由
  kcoder-skills-bundle 物化进 web profile。
