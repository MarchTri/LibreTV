# LibreTV 项目深度审计与中长期开发演进规划

> **审计基线**：目标仓库 `D:\text1\agy\LibreTV`，分支 `main`，提交 `a410219`（`refactor(D-04)`），工作树干净。  
> **审计性质**：100% 只读源码与配置分析，未修改任何项目文件，未安装依赖，未读取 `.env` 或 `data/libretv-store.json` 中的任何密钥值。  
> **事实口径说明**：本报告严格区分四类信息——**[已验证事实]**（直接来自源码、配置或 Git 历史，附精确文件路径与行号）、**[合理推断]**（基于已验证代码的逻辑推演）、**[未来建议]**（面向后续演进的工程与产品设计）、**[待确认事项]**（需要项目负责人决策的分支）以及 **[未运行验证]**（因只读约束未启动实机容器、未执行 `npm test` / `npm run build` 或外网真实采集源联调的内容）。

---

## 1. 项目现状与整体评价

### 1.1 项目当前所处的真实阶段

**[已验证事实]** 截至 `a410219`，LibreTV 已经完成了从早期静态/单体聚合搜片站（v2/v3）向 **前后端分离 Monorepo（`apps/web` + `apps/api` + `packages/shared`）+ 四容器编排（`nginx` + `web` + `api` + `danmu-api`）** 的代际跨越。代码库当前规模约为 **271 个业务源码文件（约 53,930 行，不含 5.61 MB 字体二进制）** 与 **96 个单元测试文件（约 15,707 行）**。

最近连续十余个提交（`v4.1-batch-1` 至 `v4.1-batch-7`、`A-01` 至 `D-04`）集中完成了高强度的止血与结构收敛：
- 修复了播放器全屏泛白、弹幕层被 `<video>` 遮挡、移动端顶栏拥挤、公告 CRUD 静默失败、脱敏导出泄密、SSRF 连接池与 DNS 缓存等 P0/P1 缺陷；
- 将 `server-store`、`watch/page.tsx`、`player-shell.tsx`、`watch-sidebar-tabs.tsx`、管理后台面板与 28 个 `@libretv/shared` 垫片拆分归位，完成了相当扎实的代码整洁度重整。

### 1.2 客观综合评价

如果把一个「真正每天能安心交给自己和家人长期使用」的成熟私人影视平台定义为 **100 分**，当前 LibreTV 的真实完成度大约在 **65–70 分**（**高功能密度、强安全意识、视觉基座成型，但“最后一公里闭环”与“数据存储/多端同步可靠性”尚未过关**）：

1. **显著优势（已具备领先同类开源聚合站的底子）**：
   - **安全与边界意识极强**：服务端统一 `ssrf.ts`（连接层 `safeLookup` + 应用层预检 + 逐跳重定向复检 + IPv4-mapped IPv6 归一化 + 内部弹幕侧车 origin 钉死白名单）、AES-256-GCM 敏感字段加密、`guardAdminRequest` 角色校验、AI 服务端锁定 System Prompt 与越狱拦截，整体安全设计在个人自托管影视项目中属于第一梯队。
   - **视觉设计体系清晰且克制**：[`DESIGN.md`](file:///D:/text1/agy/LibreTV/DESIGN.md) v5（纯净珍珠白画廊 + 哑光放映厅暗色 + 全端悬浮液态玻璃导航 + 全仓零 Emoji 守卫 [`no-emoji.test.ts`](file:///D:/text1/agy/LibreTV/tests/no-emoji.test.ts)）已形成高度辨识度。
   - **播放内核工程细致**：HLS 分片预加载 + Cache Storage 缓存合成真实 `costMs` 防止 ABR 误判（[`hls-loader.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/hls-loader.ts)）、指数退避恢复策略（[`playback-recovery.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/playback-recovery.ts)）、CORS 安全的 Web Audio 音量放大与深夜 DRC（[`volume-boost.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/volume-boost.ts)）、按剧名归类且按片尾倒算 `tail` 的跳过引擎（[`skip-marks.ts`](file:///D:/text1/agy/LibreTV/packages/shared/src/skip-marks.ts)）。

2. **核心短板（距离“日常零操心成熟产品”的真实落差）**：
   - **“功能广度”显著超前于“闭环深度”**：过去为了追赶功能蓝图快速铺设了 30+ 个特性，但源码核查发现多个关键能力存在**断链、死配置或表面实现**（详见第 3、5 节）：例如播放进度更新从不触发云同步、青少年模式 `teenMode` 仅展示文字徽章无任何服务端/前端拦截、后台代理配置 `proxyConfig.upstreamProxy` 落盘后从未被网络层读取、AI 字幕翻译每批 25 条在服务端被 600 字符硬截断、追更通知设置界面与 `volumeBoost` 开关在重构中消失、私有 NAS/WebDAV 仅扫描顶层目录且无鉴权代理流。
   - **单文件 JSON 同步落盘的隐形定时炸弹**：全局配置、所有账号会话、所有成员的同步历史/片库/片单/含 base64 截帧的高光影记全部挤在同一个 `data/libretv-store.json` 中，且每次写入在 Node.js 主线程执行 `structuredClone` + `isDeepStrictEqual` + `JSON.stringify(..., null, 2)` + `fs.writeFileSync`（[`storage.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/lib/server-store/storage.ts#L107-L154)）。
   - **文档与代码已产生多处漂移**：Bangumi 已从首页与 `/weekly`、`/anime` 下线改为 CMS 动漫目录直聚，但 [`README.md`](file:///D:/text1/agy/LibreTV/README.md#L50-L53) 仍描述三源推荐与 Bangumi 放送日历；`manifest.ts` 仍残留旧版暗蓝黑主题色。
   - **前端 UI 与集成测试完全空白**：96 个测试文件全部是纯逻辑/API 路由单测，零组件渲染测试、零 E2E 浏览器回归测试，且 CI 既未覆盖生产容器所用的 Node 20，也未运行 `npm run build`。

---

## 2. 当前技术架构分析

### 2.1 整体架构图（基于当前已验证代码）

```mermaid
flowchart TD
  subgraph Client["客户端浏览器 / PWA（PC · 平板 · 手机 · TV）"]
    WebUI["Next.js 15 App Router + React 19\nTailwind v5 + framer-motion"]
    Player["播放引擎：ArtPlayer + hls.js + mpegts.js + mux.js\nCacheStorage 分片预载 / WebAudio DRC"]
    LocalStore["本地状态与存储\nZustand（localStorage 节流） + Dexie（IndexedDB v5）"]
  end

  subgraph Edge["入口与网关（libretv-nginx:80 -> HOST_PORT）"]
    Nginx["Nginx 1.27 Alpine\n静态强缓存 / 图片边缘缓存 / 流式接口零缓冲"]
  end

  subgraph Services["容器化业务服务（libretv-net）"]
    WebSrv["libretv-web :3000\nNext.js Standalone（纯前端，零 /api 路由）"]
    ApiSrv["libretv-api :8081\nHono + NextResponse 兼容层 + undici SSRF 池"]
    DanmuSidecar["libretv-danmu-api :9321\n第三方 danmu_api 侧车（dandan-compat）"]
  end

  subgraph Persistence["持久化与外部上游"]
    JsonStore[("data/libretv-store.json\nAES-256-GCM 密文字段 + 明文 JSON 骨架")]
    Upstreams["外部上游：Apple CMS / 豆瓣 / 60s API\nM3U+EPG / AI 中转站 / Alist+WebDAV / zxz 弹幕"]
  end

  Client --> Nginx
  Nginx -->|"/api/*"| ApiSrv
  Nginx -->|"页面与 /_next/static"| WebSrv
  ApiSrv -->|"DANMAKU_INTERNAL_URL 钉死白名单"| DanmuSidecar
  ApiSrv -->|"同步 readFileSync / writeFileSync"| JsonStore
  ApiSrv -->|"undici SSRF Agent / ProxyAgent"| Upstreams
```

### 2.2 分层技术栈与架构体检

| 维度 | 现状（已验证事实） | 架构评估与对中长期演进的支撑度 |
|---|---|---|
| **前后端分离度** | `apps/web` 已彻底剥离 `src/app/api`，通过 `next.config.ts` dev rewrites 或生产 Nginx 同域反代访问 `apps/api`。`packages/shared` 已收敛 20+ 纯算法与 DTO 模块（`a410219`）。 | **高（同域模式成熟，分域模式有漏网之鱼）**。前端仍有 12+ 处直接调用裸 `fetch('/api/...')`（未走 `apiPath()` 与 `credentials: 'include'`），在配置 `NEXT_PUBLIC_API_BASE` 分域部署时会失效。 |
| **后端路由架构** | [`index.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/index.ts#L62-L79) 用 Hono 遍历 [`registry.generated.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/routes/registry.generated.ts) 懒加载 52 个原 Next.js 风格 `route.ts`，并通过 [`next-server.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/lib/next-server.ts) 模拟 `NextResponse.json` / `cookies.set`。 | **够用但存过渡债**。该适配层优雅保留了全部既有路由单测；但 52 个路由缺少统一的请求体大小限制、统一 Zod/Schema 入参校验、统一速率限制中间件，且 `registry.generated.ts` 靠人工/脚本维护，漏登即 404。 |
| **数据存储与持久化** | 全部服务端状态（配置、账号、会话、源健康记录、AI 用量、反馈队列、分享片单、**全量用户的 `userSyncData`**）统一保存在单文件 `data/libretv-store.json`（[`types.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/lib/server-store/types.ts#L184-L215)），采用 `tmp + renameSync` 原子写与损坏备份（[`storage.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/lib/server-store/storage.ts#L35-L154)）。 | **中长期最大瓶颈（不可支撑 1–2 年多成员成长）**。原因：① 全库同步阻塞写盘（`structuredClone` + `isDeepStrictEqual` + `JSON.stringify` + `writeFileSync`）；② 高频写（登录/同步/AI 每次调用双写/巡检）与大体积用户数据（含 320px JPEG base64 影记截帧、无上限的 `progress` 表）耦合在同一文件；③ 缺乏按用户分片或 SQLite 事务查询能力，无法支撑服务端历史统计、服务端追更定时扫描、或 NAS 媒体索引库。 |
| **缓存与性能表现** | 后端 `fetch-utils.ts` 具备 500 条 LRU TTL 缓存 + Singleflight + SWR（[`fetch-utils.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/lib/fetch-utils.ts#L250-L350)）；`ssrf.ts` 具备 60s DNS 缓存与分桶 Keep-Alive 连接池；Nginx 启用 512MB 图片缓存与静态 immutable 缓存。前端关闭了 5.61 MB 字体 `preload`（[`layout.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/layout.tsx#L11)）。 | **中高（已从“卡顿”大幅改善，但仍有局部隐患）**。① 字体仍是 5.61 MB 原始 `.ttf`（未转子集 `.woff2`），一旦命中 `font-display` 仍消耗 5.6 MB 流量；② Nginx `$libretv_proxy_cache_skip` 正则无法匹配带 URL 编码查询串 `%3F` 的图片链接，且缓存目录未挂卷；③ `/admin` 每次打开或保存均并发重拉全部 9 个接口（[`admin/page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/admin/page.tsx#L122-L150)）。 |
| **播放器与媒体处理** | ArtPlayer 5 + hls.js + mpegts.js + mux.js；自定义 `CacheFirstHlsLoader` 集成广告分片剔除与预加载缓存命中；Web Audio 软限幅与 DRC；`PlaybackRecovery` 分级恢复。 | **高（架构扎实，具备继续深化基础）**。短板在于仅支持浏览器原生可解码格式（H.264/部分 HEVC/AAC），对 NAS 中常见的 MKV/AC3/DTS/外挂内封字幕缺乏服务端转封装能力，且纯浏览器直连跨域视频受 CORS 限制时无法截图、无法 Web Audio 增强。 |
| **数据源与私有源管理** | 后台 `/admin` 统一维护 Apple CMS、TVBOX、源列表订阅、M3U+EPG、私有 Alist/WebDAV；`source-monitor.ts` 定时巡检 + 连续失败熔断 + 6 小时半开自愈；支持 AI 分类。 | **公网采集站管理成熟，私有 NAS 接入极初级**。巡检器在容器运行 3 分钟后会自动将 `sourcesConfigured` 置 `true` 导致 `.env DEFAULT_SOURCES` 永久冻结（[`source-monitor.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/lib/source-monitor.ts#L209-L214)）；WebDAV 仅支持 `Depth: 1` 且无服务端代理流，Alist 仅平铺单文件无剧集聚合。 |
| **AI 服务接入与管理** | OpenAI 兼容中转站池、AES-256-GCM 密钥加密、主备优先级故障转移、成员每日调用次数限额、服务端锁定 5 个业务场景的 System Prompt 与越狱拦截（[`ai-prompts.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/lib/ai-prompts.ts)）。 | **安全架构优秀，业务细节有硬伤**。无 AI 时核心搜播功能 100% 独立可用；但 `MAX_USER_INPUT_CHARS = 600` 截断了 25 条一批的字幕翻译请求；`todayTokens` 恒为 0；每次 AI 请求同步写两次大 JSON 文件。 |
| **用户系统与权限管理** | 支持单密码（`.env PASSWORD`）与多账号模式、三种注册策略（开放/邀请码/审核）、HttpOnly HMAC Cookie、服务端设备会话记录与踢下线、登录 IP 内存限流。 | **鉴权底座稳固，家庭分级控制形同虚设**。`teenMode` 在后端所有内容检索接口与前端过滤器中均**零生效逻辑**；访客/只读分享链接点播放仍强制要求站内登录。 |
| **多端适配情况** | 桌面/平板顶部悬浮玻璃胶囊、手机顶胶囊 + 5 项底 Dock + 应用内 `SuperIsland`、Media Session API、基础 TV 方向键几何焦点算法（[`tv-focus.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/tv-focus.ts)）、Web Manifest。 | **PC/手机视觉优秀，PWA 与 TV 处于初级态**。无 Service Worker；`manifest.ts` 颜色未跟进 v5；TV 端缺乏针对 10-foot UI 的布局与遥控器返回/焦点记忆适配；移动端片库卡片操作按钮依赖 `hover` 导致触屏难发现。 |
| **部署与运维** | 四容器 `docker-compose.yml` + 非 root Alpine 镜像 + 一键 PowerShell 上传脚本 + GitHub Actions 多架构发版。 | **部署门槛低，长期无人值守防护不足**。缺少容器日志轮转与内存上限；`api` 硬依赖第三方未锁版本标签的 `danmu-api:latest`；缺少自动定期备份机制；CI 未测试 Node 20 与 `npm run build`。 |
| **自动化测试与质量保障** | 96 个 Vitest 单测文件（Shared 19 / API 49 / Web-lib 26 / Repo-guard 2）+ TypeScript `strict` + ESLint 9。 | **纯逻辑测试强，UI/端到端零防护**。无 jsdom/RTL 组件测试，无 Playwright 端到端冒烟，无法拦截 DOM 叠层、CSS 失效、交互断链类回归。 |

**架构总结论**：当前「Next.js 纯前端 + Hono 独立后端 + `@libretv/shared` 共享包 + Nginx 反代」的 Monorepo 架构**完全正确且足够支撑未来 2–3 年的产品演进，不需要推倒重来，也绝不应引入微服务或分布式中间件**。真正需要平滑演进的唯一底层瓶颈，是将**单文件 `libretv-store.json` 拆分为「低频加密配置」与「高频/增长型业务数据（推荐轻量单文件 SQLite，如 Node 内置 `node:sqlite` 或 `better-sqlite3`）」**。

---

## 3. 现有功能完成度矩阵

> 完成状态严格按照九类划分：`已完成且运行稳定` / `已实现但存在明显缺陷` / `已实现但体验不完善` / `部分实现` / `仅存在界面或占位逻辑` / `已规划但尚未实现` / `完全缺失` / `功能重复或已经失去实际价值` / `暂时无法验证`。

| 功能模块 | 当前实现情况 | 完成状态 | 存在问题 | 代码依据 | 后续建议 |
|---|---|---|---|---|---|
| **首页发现与 Hero 焦点区** | 非对称左文右画、光学背光、自动轮播、豆瓣/影视热榜双模式切换与无限加载。 | 已实现但体验不完善 | ① Hero 简介全部是写死的模板文案，非影片真实简介；② 主按钮「立即播放」与次按钮「切换片源」绑定同一 `onPick` 回调，均跳搜索页而非秒播；③ 点击卡片离开首页丢上下文。 | [`hero-showcase.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/components/hero-showcase.tsx#L97-L99), [`douban-section.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/components/douban-section.tsx#L160-L161) | 补真实简介字段；「立即播放」接入并行测速秒播；引入统一影片详情抽屉/页。 |
| **首页「继续观看」横栏** | 订阅当前 `profileId` 最近 3 条本地 `db.history`，展示 16:9 封面、细进度条与剩余时长。 | 已实现但存在明显缺陷 | ① 依赖本地 IndexedDB，播放中/暂停不触发服务端同步，跨设备打开看不到最新记录；② 私有 NAS 源历史缺少直链恢复通道；③ 点击更新时间戳未触发同步；④ 缺少单条快捷移除。 | [`continue-watching.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/components/continue-watching.tsx#L35-L66), [`watch/page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/watch/page.tsx#L320-L368) | 打通暂停/离页/节流云同步；支持右键/长按移除单条；修复私有源续播。 |
| **多源聚合搜索 & 搜索 2.0** | 服务端并发多源分页抓取、NDJSON 流式返回、同名归并、画质/速度/更新排序、智能一键秒播、AI 别名扩搜。 | 已完成且运行稳定 | ① 默认只搜已勾选源但无统一「单源失败重试」；② `SearchFallbackBar` 中 AI 纠错直调裸 `/api/ai/chat`；③ 无法按演员/导演精准检索（仅当关键词搜片名）；④ 封面洗白仅限豆瓣/热榜，采集站糊图未自动补全。 | [`search/route.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/routes/search/route.ts), [`page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/page.tsx#L286-L410) | 补全 `apiPath()`；接入元数据封面补全缓存；优化“搜源+直进播放”一步体验。 |
| **分类发现 `/discover`** | 频道/地区/题材/排序组合筛豆瓣、URL 持久化、「不感兴趣」隐藏、AI 口味校准按钮。 | 已实现但存在明显缺陷 | ① 读取 `db.history` 未按 `profileId` 隔离，多账号串记录；② `disliked` 存裸 `localStorage` 不跨端同步；③ 本地口味重排用片名前 2 字（`title.slice(0,2)`）匹配，极易误召回；④ 裸调 `/api/ai/chat`。 | [`discover/page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/discover/page.tsx#L31-L69), [`discover/page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/discover/page.tsx#L144-L175) | 按 `profileId` 隔离并同步负反馈；改用片库 `typeName`/题材标签做权重重排。 |
| **本周更新 `/weekly`** | 北京时间 UTC+8 七日归桶、CMS 近 7 天更新 + 豆瓣热榜聚合、每日计数、频道/排序过滤。 | 已实现但体验不完善 | ① 「追更」按钮存孤立 `localStorage`（`libretv-followed-shows`），与 `/library` 「在看」完全割裂且不跨设备同步；② 仅支持前端过滤已拉取页的追更项；③ 点豆瓣来源卡片跳搜索页断层。 | [`weekly/page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/weekly/page.tsx#L18-L152) | 将「追更」统一并入 `db.library`（`watching`），打通日历与片库双向联动。 |
| **动漫中心 `/anime`** | 改为直连站内动漫源/综合源动漫目录聚合，支持国漫/日漫/欧美/剧场版/连载与排序，点击直弹 `DetailModal`。 | 已实现但体验不完善 | ① 之前投入开发的 Bangumi 放送日历已下线但 `README.md` 与 `/api/bangumi/calendar` 路由仍残留；② 完全依赖采集站动漫分类质量，无新番放送星期表与豆瓣口碑评分。 | [`anime/page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/anime/page.tsx#L1-L243), [`bangumi/calendar/route.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/routes/bangumi/calendar/route.ts) | 明确保留策略：清理死代码与过期文档，或在 `/weekly` 番剧频道补充可开关的放送表参考。 |
| **短剧专场 `/shorts`** | 桌面 9:16 舞台 + 移动端沉浸全屏滑切、题材筛选、选集、倍速、进度与收藏保存。 | 暂时无法验证（代码逻辑基本完整） | ① 完全依赖采集站短剧分类返回结果，部分普通源可能返回大量非竖屏伪短剧；② 播放进度与收藏变更需核实是否全部触发云同步；③ 移动端实际手势阻尼与真机 HLS 切集流畅度未实测。 | [`shorts/page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/shorts/page.tsx#L152-L260), [`search/route.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/routes/search/route.ts#L202-L259) | 补全真机测试与同步触发；加强短剧源标注与低质条目标记。 |
| **视频播放器核心（点播）** | ArtPlayer 5 + hls.js + 切集/换源实例复用、分片预加载缓存、分级恢复、卡顿 5 秒自动热换源、三套皮肤、色彩滤镜、长按倍速、AB 循环。 | 已完成且运行稳定（局部有缺陷） | ① 睡眠定时结束或关闭时调用 `setAudioVolumeFactor(1)` 强制拉回 100% 音量；② `volumeBoost` 完整实现但前端丢失了开关 UI；③ 跨域直连流无法使用 Canvas 截图与 Web Audio DRC（浏览器限制，但未给出代理切换提示）。 | [`player-shell.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/components/player-shell.tsx), [`player-api.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/components/player-shell/player-api.ts#L90-L94), [`volume-boost.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/volume-boost.ts) | 修复睡眠定时恢复原音量；在播放器设置 Tab 补回 `volumeBoost` 开关；为截帧/DRC 提供明确降级引导。 |
| **智能跳过片头片尾** | 按剧名持久化多段跳过（片头/中段/片尾按 `tail` 倒算）、撤销提示、非模态打点面板、一键时长估算推荐。 | 已实现但体验不完善 | 文档宣称的「音频静音与黑场特征自动识别」并未实现，实际仅为固定时长分段写死（≥30m 跳 90s/120s）；且 `skipMarks` 存在 Zustand `localStorage`，**不随账号云同步**。 | [`skip-marks.ts`](file:///D:/text1/agy/LibreTV/packages/shared/src/skip-marks.ts#L373-L397), [`store.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/store.ts#L455) | 诚实对齐文案（改称“常用时长预设”）；将 `skipMarks` 纳入账号云同步（全家用同一份片头片尾标记极高价值）。 |
| **广告分片过滤 2.0** | `hls-loader.ts` 在 manifest 层基于 `stripAdGroups`（`#EXT-X-DISCONTINUITY` 与域名黑名单）剔除插播广告；播放页提供「这段是广告」按钮。 | 部分实现 | 「这段是广告」按钮实际是固定快进 30s + 本地记中段跳过 + 发一条文本报修给管理员，并不会自动识别当前分片域名或自动净化，但按钮提示文案仍写「上报域名到全局黑名单」。 | [`hls-loader.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/hls-loader.ts#L50-L63), [`watch/page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/watch/page.tsx#L645-L672) | 修正提示文案；后续从 hls.js 当前 `frag.url` 自动提取疑似广告分片 host 供管理员一键核准入黑名单。 |
| **跨站聚合弹幕** | `danmu-api` 侧车（dandan-compat）+ `danmu.zxz.ee` 双向读写 + B站直链解析 + 去重/屏蔽词/高能曲线/发射条/手动纠偏与诊断提示。 | 暂时无法验证（链路代码较完整） | ① 高度依赖第三方 `logvar/danmu_api:latest` 镜像与上游平台风控；② `/api/danmaku` 与 `/api/danmaku/send` 在前端未走 `apiPath()`；③ 缺乏本地自托管弹幕存储，单依赖 `danmu.zxz.ee` 公共库。 | [`danmaku/route.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/routes/danmaku/route.ts), [`use-watch-danmaku-subtitle.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/components/watch/use-watch-danmaku-subtitle.ts#L89-L161) | 统一走 `apiPath()`；锁定侧车版本并解耦硬启动依赖；可选支持家庭自有弹幕本地落库。 |
| **多语言外挂字幕 & AI 翻译** | 支持拖入 `.srt/.vtt/.ass`、自动编码识别、双语模式、±0.5s 偏移、样式定制、IndexedDB 翻译缓存。 | 已实现但存在明显缺陷 | ① **严重 Bug**：每批发送 25 条字幕到 `/api/ai/chat`（~1300 字），服务端 `ai-prompts.ts` 按 `MAX_USER_INPUT_CHARS = 600` 强行截断，导致每批后半段全部翻译丢失，且整部片耗尽每日配额；② `.ass` 仅剥离特效标签转纯文本渲染；③ 缺少在线字幕库搜索挂载（如 OpenSubtitles / Shooter / Zimuku）。 | [`subtitle.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/subtitle.ts#L35-L59), [`ai-prompts.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/lib/ai-prompts.ts#L20-L60) | 为字幕翻译开辟独立 `subtitle_translate` 场景放宽单批字符与配额策略（按字符数动态分批 ≤ 1500 字）；后续增加在线字幕检索。 |
| **我的片库 `/library` 与观影统计** | 在看/想看/已看/片单/影记五态管理、片单分享、手动同步按钮、静默追剧检查、统计弹窗与 AI 口味报告。 | 已实现但存在明显缺陷 | ① **观影时长算法严重失真**：跳到第 50 集看 10 秒按 49×40 分钟算成 32.6 小时，回看第 1 集直接归零；本月时长只算最后 1 集当前秒数；② 触屏端卡片编辑/删除按钮 `opacity-0 group-hover:opacity-100` 无法直观触发；③ 裸调 `/api/share`、`/api/notify`、`/api/ai/chat`。 | [`library/page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/library/page.tsx#L363-L382), [`library-stats-modal.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/components/library-stats-modal.tsx#L30-L79) | 新增真实观影会话累计表（增量记秒）；移动端常驻轻量「…」操作菜单；重构统计口径。 |
| **跨设备云同步 & WebDAV 备份** | 登录后 `/api/sync` 双向 LWW 合并 + 30 天墓碑；设置抽屉内提供 WebDAV 手动上传/恢复。 | 已实现但存在明显缺陷 | ① **同步断链**：播放页 `handleProgress` 从不调用 `scheduleSync`，且 `scheduleIdleSync` 单次会话只跑一次，导致看完关闭后进度根本没上传；② `progress` 表无上限且无墓碑，清空历史后下次同步全量复活；③ 全用户数据含影记截帧挤在单 JSON 文件同步落盘；④ WebDAV 密码明文存在前端 `localStorage`；⑤ 本地 JSON 导入/导出缺少 UI 入口。 | [`sync-client.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/sync-client.ts#L156-L160), [`sync.ts`](file:///D:/text1/agy/LibreTV/packages/shared/src/sync.ts#L95-L101), [`watch/page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/watch/page.tsx#L359-L368), [`source-manager.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/components/source-manager.tsx#L415-L443) | P0 修复播放暂停/节流/离页同步 + `progress` 墓碑与裁剪；中期迁入 SQLite 并分离截图文件存储；移除明文密码持久化。 |
| **追更推送通知（TG/Bark/企微）** | 后端 `/api/notify` 已实现三渠道发送，`library/page.tsx` 有触发代码。 | 仅存在界面或占位逻辑（后端已写但入口消失） | ① 前端设置面板中**完全没有配置 `notifySettings` 的 UI**，用户无法开启或填 Token；② 触发机制错误——只在打开 `/library` 时才由前端触发，背离“后台主动推送”本质；③ Telegram 推送未走 `runWithSSRFProtection`，无法使用 `HTTPS_PROXY`。 | [`notify/route.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/routes/notify/route.ts#L39-L48), [`library/page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/library/page.tsx#L126-L142), [`store.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/store.ts#L470-L477) | 将通知通道凭据迁至服务端加密配置，由后端定时任务扫描所有开启追更用户的「在看」剧集并主动推送。 |
| **系列宇宙自动串联 & 剧透防火墙** | `series-link.ts` 解析季数/续集序号；`detail-modal` 与 `watch` 展示同系列链接与未看集数模糊；AI 伴看支持 `antiSpoiler` 标志。 | 部分实现 | ① 系列串联仅扫描用户本地 `library + history`，没看过的续集完全查不到；② `ai-tab.tsx` 永远显示「防剧透锁定至第 X 集」徽章，但未加入「在看」时实际传给后端的是 `antiSpoiler: false`！ | [`series-link.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/series-link.ts#L100-L127), [`ai-tab.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/components/watch-sidebar/ai-tab.tsx#L228-L231), [`watch/page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/watch/page.tsx#L1416) | 修复 `ai-tab` 默认开启防剧透或让徽章与真实状态一致；系列串联接入豆瓣/TMDB 或站内搜同名季数。 |
| **AI 智能化体系（选片/伴看/搜片/分类）** | `⌘K` 自然语言选片、首页 AI 聚合搜、播放页 AI 伴看、口味画像、后台源分类；服务端锁定 Prompt + 防越狱 + 故障转移。 | 已实现但存在明显缺陷 | ① 字幕翻译被 600 字截断；② `todayTokens` 统计恒为 0；③ 每次 AI 请求两次同步重写全库 JSON；④ 缺少“上一集剧情回顾”、缺少多轮上下文清晰的选片对话、多处裸调 `/api/ai/chat`。 | [`ai-relay.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/lib/ai-relay.ts#L250-L261), [`ai-prompts.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/lib/ai-prompts.ts#L20-L60) | 补全 Token 统计（含 SSE `stream_options.include_usage`）；解耦用量落盘；补齐实用场景并收口调用层。 |
| **IPTV 直播与多画面同屏** | M3U 聚合、分组筛选、HLS/FLV 代理转发、失败自动切备源、XMLTV EPG、1/2/4 分屏切换。 | 暂时无法验证（架构较完整） | ① Nginx 对 `/api/live/stream` 配了 `proxy_read_timeout 300s`，长直播若上游短暂停顿可能被切断；② EPG 预约提醒仅前端生效（关闭标签即失灵）；③ 直播收藏 `liveFavorites` 存在 `localStorage` 不跨端同步。 | [`live/page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/live/page.tsx), [`nginx.conf`](file:///D:/text1/agy/LibreTV/deploy/nginx.conf#L65-L78) | 放宽直播流代理读取超时；将 `liveFavorites` 纳入云同步；明确 EPG 提醒仅页面开启时有效或接入推送。 |
| **一起看 & 跨屏接力 & 片单分享** | 内存房间 + SSE 25s 心跳同步播放/聊天；二维码 + URL 接力 + Remote Playback API；加密/公开只读片单页。 | 已实现但体验不完善 | ① 一起看与分享页多处裸调 `/api/...`；② 分享片单页点影片跳 `/watch` 直接撞登录墙，站外朋友无法观看；③ 扫码接力若目标设备未登录或无对应 `sourceKey` 会失败；④ Remote Playback / AirPlay 仅 Safari/部分 Chrome 支持，无 DLNA 能力。 | [`party.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/lib/party.ts), [`party-client.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/party-client.ts), [`share/[token]/page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/share/[token]/page.tsx#L155-L163) | 修复 `apiPath()`；分享片单明确标注“站内成员可直播/访客可查看片单与搜索片名”；扫码接力兼容未匹配源时自动按片名聚合搜源。 |
| **私有 NAS / Alist / WebDAV 混合片库** | 后台可配置 Alist/WebDAV 源并测活，搜索时置顶结果，支持点击直播。 | 部分实现（实用度低） | ① WebDAV 仅 `Depth: 1` 无法扫描子文件夹，且直链不带 Basic Auth 浏览器无法播放；② Alist 平铺单文件无剧集分组，且公网访问家庭内网 IP 无法直连播放、缺签名 Token；③ 内网地址复用 `LIVE_ALLOW_PRIVATE=1` 开关易混淆。 | [`alist-source.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/lib/alist-source.ts#L70-L221) | 阶段五重构为真正的「私有源网关」：独立内网放行策略、服务端受控鉴权流代理（支持 HTTP Range 拖动）、Alist 目录/剧集聚合或 Emby/Jellyfin API 接入。 |
| **全局命令板 `⌘K`** | 快捷键唤起、模糊搜本地历史/近期直播、在线直搜、AI 选片、快捷指令。 | 已实现但存在明显缺陷 | ① 查 `db.history` 未按 `profileId` 隔离；② 搜片写 `db.searchHistory` 无视 `incognitoMode`；③ 未检索 `db.library`（与 README 宣称不符）；④ 裸调 `/api/ai/chat`。 | [`command-palette.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/components/command-palette.tsx#L119-L173) | 补齐 `profileId` 过滤、`incognitoMode` 判断与片库本地秒搜。 |
| **独立管理后台 `/admin` 与安全策略** | 7 大面板（总览、影视/直播/私有源、AI 池、弹幕/广告、站点/公告、用户/注册/会话、待办/运维），严格 `guardAdminRequest`。 | 已实现但存在明显缺陷 | ① **`proxyConfig.upstreamProxy`/`noProxy` 写入后全后端零读取，完全无效**；② **青少年锁 `teenMode` 全站无拦截逻辑**；③ 每次进后台或保存重拉 9 个 API；④ `source-monitor` 首轮巡检会冻结 `.env DEFAULT_SOURCES`；⑤ 缺少数据备份下载/一键恢复功能。 | [`admin/system/route.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/routes/admin/system/route.ts#L48-L66), [`ssrf.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/lib/ssrf.ts#L356-L386), [`admin/page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/admin/page.tsx#L122-L150) | 立即打通 `proxyConfig` 至 `ssrf.ts` 与 `teenMode` 至所有内容接口；按 Tab 懒加载后台数据；新增全量加密备份与恢复。 |
| **离线批量下载** | 支持单集/多集加入队列、m3u8 分片拉取、mux.js 转封装 MP4、FS Access 直写或内存 Blob 下载。 | 暂时无法验证（核心单测完整） | 浏览器端大体积连续剧下载仍受移动端内存上限与后台标签挂起限制（iOS/Android 浏览器切后台即停）；无断点续传。 | [`m3u8-downloader.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/m3u8-downloader.ts), [`download-manager.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/components/download-manager.tsx) | 明确提示“桌面端长剧推荐 FS Access 直写，手机端仅适合短集/单集”，不做高复杂度浏览器后台下载黑客方案。 |
| **PWA / 小米澎湃 OS 4 超级岛 / TV 适配** | `manifest.ts` + 图标；Media Session API + 应用内 `SuperIsland` + `NativeLiveActivityBridge` 契约；基础 TV 方向键导航。 | 部分实现 | ① 无 Service Worker，仅支持桌面图标启动；② `manifest.ts` 残留旧版 `#111111`/`#0b101a` 色值；③ 原生小米焦点通知需另建 Android/Capacitor 壳（当前仅接口定义）；④ TV 端在弹窗、虚拟列表与播放页遥控器体验不完整。 | [`manifest.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/app/manifest.ts#L10-L11), [`live-activity-bridge.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/live-activity-bridge.ts), [`tv-focus.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/tv-focus.ts) | 同步 `manifest.ts` 配色至 v5；按需评估轻量 SW；明确 Web/PWA/原生能力边界，不虚造浏览器做不到的系统级超级岛。 |
| **遗留代码（`bangumi` 路由、客户端旧加源 store Actions）** | `bangumi/calendar/route.ts` 与 `store.ts` 内大量 v3 客户端加源方法仍在仓库中。 | 功能重复或已经失去实际价值 | 增加代码阅读与维护噪音，造成文档与实现认知偏差。 | [`store.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/store.ts#L484-L530), [`bangumi/calendar/route.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/routes/bangumi/calendar/route.ts) | 下阶段按规划清理或显式归档，保持单仓精简。 |

---

## 4. 用户体验问题与潜在需求

沿着真实用户最高频的完整闭环逐环走查代码：

> **打开网站 → 浏览影视 → 搜索影片 → 查看详情 → 选择播放源 → 播放视频 → 切换剧集 → 退出播放 → 继续观看**

### 4.1 逐环节体验体检

| 使用环节 | 现状真实链路（基于源码） | 发现的摩擦、断层与隐形痛点 |
|---|---|---|
| **1. 打开网站** | 访问 `/` -> `AuthProvider` 查 `/api/status` -> 登录后加载 `HeroShowcase` + `ContinueWatching` + `HotListView/DoubanView` -> 1.5s 后触发 `scheduleIdleSync`。 | ① **首屏字体体积隐忧**：即使关闭了 `preload`，只要渲染 Hero/品牌字标即触发 **5.61 MB** `.ttf` 下载，在手机 4G/弱网或海外小水管 VPS 上仍会明显拖慢媒体与封面加载。② 首页 Hero 简介永远是统一占位句，毫无选片信息量。 |
| **2. 浏览影视** | 在首页、`/discover`、`/weekly`、`/anime` 浏览海报墙。 | ① **浏览体验割裂（最大体验断层之一）**：在 `/anime` 点海报会直接弹出 `DetailModal` 选集播放；在 `/weekly` 点 CMS 条目直接跳 `/watch`、点豆瓣条目却跳首页搜索；在首页和 `/discover` 点任何豆瓣/热榜海报，**全部粗暴跳转 `/?s=片名`**，既丢失当前筛选/滚动位置，又被迫再等 2–8 秒全源搜索并手动再点一次卡片！② Hero 上「立即播放」和「切换片源」两个按钮干的是同一件事（都跳 `/?s=片名`），用户直觉落空。 |
| **3. 搜索影片** | 顶栏输入或 `⌘K` 唤起 -> `/?s=...` 流式多源并发 -> `AggregatedCard` 归并展示。 | ① **搜索等待焦虑与错配**：同片名常混杂预告片、解说、同名老电影，虽然有 `matchRank`，但卡片仅展示单一采集站的糊图与简短 `remarks`；② `⌘K` 宣称秒搜片库但实际搜不到 `db.library`；③ 搜演员/导演名时，采集站 `?ac=videolist&wd=` 很多源只匹配片名不匹配主演字段，导致点击详情页主演标签经常搜出 0 结果。 |
| **4. 查看详情** | 点搜索卡弹出 `DetailModal`，调 `/api/detail` 获取简介/演员/集数/系列串联。 | ① 详情信息完全受制于单个采集站的烂数据（简介残缺、画质标注混乱、常无豆瓣评分、无高清剧照）；② 「同系列上一部/下一部」只能关联本地历史/片库里**已经看过的**，新剧几乎永远不显示；③ 没有「站内同名跨源直接切线路」视图——想看另一采集站的同部剧集必须退回搜索页展开卡片重新进详情。 |
| **5. 选择播放源** | 点卡片内「秒播」或点某源进详情再选集；播放中点「切换资源」触发 `SwitchSourceModal`。 | ① 点击秒播只并行测试前 4 个候选源的 `/api/detail` 响应速度（[`page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/page.tsx#L380-L393)），但**采集站接口响应快 ≠ 视频 CDN 播放流流畅/清晰**，经常秒进一个 480P 卡顿源或带赌博插播广告的源；② 用户记住“哪个源最稳、哪个源画质好”全凭脑子，缺乏个人置顶/偏好源记忆。 |
| **6. 播放视频** | 进入 `/watch` -> 加载 ArtPlayer + HLS + 弹幕 + 跳过标记 + 历史写入。 | ① **防剧透误导**：未先点「在看」的普通播放，右侧 AI 栏仍写着「防剧透锁定至第 X 集」，实际发给 AI 的 `antiSpoiler` 为 `false`；② 睡眠定时结束把音量重置为 100%，下次开播吓一跳；③ 跨域直连流导致截帧影记、带字幕截图、深夜 DRC 悄然失效或弹窗提示受限，用户不理解为什么有时行有时不行；④ 「这段是广告」只会盲跳 30 秒，广告常为 15s 或 45s，跳完经常错过正片或仍在广告中。 |
| **7. 切换剧集** | 侧栏选集、Alt+←/→、自动连播、自动热换源。 | ① 同源内多条 `playRoutes`（如 m3u8 线路 1 / 线路 2）切换入口隐藏较深（放在「切换资源」弹窗内），用户卡顿时第一反应常去换整个采集站而不是先切站内备用线路；② 跳过标记 `skipMarks` 存在本地 `localStorage` 不云同步，在电脑上标好片头片尾，换手机看同一部剧又得重标。 |
| **8. 退出播放** | 暂停、点返回、或直接关闭浏览器标签页 / 切回桌面。 | **核心断层（P0）**：离开播放页或关掉标签页时，**全程没有触发 `/api/sync` 上传刚刚看到的进度**！并且 `scheduleIdleSync` 同会话不会二次触发，导致退出播放后跨设备同步完全失灵。 |
| **9. 继续观看** | 换另一台设备（如从电脑换到小米手机）打开首页，点击「继续观看」。 | ① 因为第 8 步未同步，手机上看到的还是昨天甚至从未同步的旧记录；② 若原采集站今天失效/被管理员下架，点击「继续观看」直接跳出死胡同页「点播源不存在，返回首页」（[`watch/page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/watch/page.tsx#L760-L771)），**没有一键“自动换源续播第 X 集第 Y 秒”的救生通道**！这在采集站频繁换域名/跑路的真实使用中是极其高频的痛点。 |

### 4.2 你可能尚未意识到的高频潜在需求

站在每天和家人一起用这套系统的真实视角，除了以上直接摩擦，还有 **6 个长期使用后一定会爆发的真实需求**：

1. **「源站失效自动无感迁移续播」**：追一部 40 集的剧追到第 28 集，原采集站突然挂了或管理员删源——当前系统直接报错断档；系统理应基于「片名 + 第 28 集 + 当前秒数」自动一键在其他健康源对齐续播，并更新历史与片库定位！
2. **「从“源站维度”升级为“影片实体维度”的统一详情与片库」**：目前历史和片库主键都是 `sourceKey_vodId`。如果某天换源看了同一部剧，片库和历史里会出现**两条同一部剧**、进度各自为战、影记分散在不同源下！长期使用半年后片库会变得凌乱。
3. **「真正的后台无人值守追更」**：把追更检查从“打开网页才查”变成服务端低频定时巡检，发现新集数直接发 Bark/Telegram/企微，手机锁屏直接看到《XX 更新至第 12 集》，点通知直达播放页第 12 集！
4. **「全设备同步用户个人偏好（不只是历史和片库）」**：包括已标好的片头片尾 `skipMarks`、弹幕屏蔽词/字号/透明度、常用倍速、直播收藏频道、负反馈「不感兴趣」列表——换设备不用重新调一遍。
5. **「家庭长辈/儿童友好模式与极简切换」**：家人用时不需要 30 个花哨按钮（AB 循环、字幕偏移、源健康分、AI 聚合搜），需要的是**真正服务端强拦截的青少年锁**，以及对长辈/客厅大屏更直观的「大字/继续看/热播/直播」直达体验。
6. **「零焦虑的运维自救与一键迁移」**：个人部署者最怕的是换 VPS、升级镜像把半年片库丢了，或者 1C1G 小鸡跑了半年被 Docker 日志撑爆磁盘。需要定时自动快照备份、单键导出/恢复全量数据（含跨机密钥提示）、以及容器日志与资源硬保护。

---

## 5. 当前主要缺陷与技术债务

按严重程度汇总本次只读审计已 100% 源码坐实的关键缺陷与技术债：

### 5.1 阻断性 / 严重功能缺陷（P0）

1. **跨设备观看进度与历史同步实际上不工作**：[`watch/page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/watch/page.tsx#L320-L368) 播放更新/暂停/离页均未调用 `scheduleSync`，仅在影片恰好属于「在看」片库且刚进页 2 秒时触发一次同步；且 [`sync-client.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/sync-client.ts#L156-L159) 每会话只跑一次空闲同步。
2. **多端同步 `progress` 表无上限且删除会复活**：[`db.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/db.ts#L246-L255) 清空历史未给 `progress` 写墓碑，[`sync.ts`](file:///D:/text1/agy/LibreTV/packages/shared/src/sync.ts#L95-L101) 对 `progress` 既不限条数也无墓碑淘汰，长期运行会导致同步载荷持续膨胀且删不掉。
3. **青少年内容分级锁（`teenMode`）完全未在业务层拦截**：全仓 grep 证实 `teenMode` 只用于登录态存储和顶栏展示文字，未在 `/api/search`、`/api/detail`、`/api/weekly`、`/api/anime` 及前端设置锁死 `filterAdult=true` 与过滤成人源。
4. **后台出网代理配置（`proxyConfig.upstreamProxy` / `noProxy`）完全失效**：[`admin/system/route.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/routes/admin/system/route.ts#L48-L54) 仅写入 JSON，[`ssrf.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/lib/ssrf.ts#L356-L386) 只读 `process.env`，从未读取 store 配置。
5. **AI 字幕批量翻译被服务端 600 字符硬截断**：[`subtitle.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/subtitle.ts#L35-L58) 每批传 25 条字幕，[`ai-prompts.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/lib/ai-prompts.ts#L20-L60) 无条件 `.slice(0, 600)` 截断，后半批静默丢失翻译且每部片消耗数十次每日配额。

### 5.2 中高严重度体验与安全缺陷（P1）

6. **多账号本地数据串户与无痕模式泄漏**：[`discover/page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/discover/page.tsx#L69) 和 [`command-palette.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/components/command-palette.tsx#L119) 读取 `db.history` 未按 `profileId` 隔离；`command-palette.tsx:142` 写搜索历史无视 `incognitoMode`；`/weekly` 与 `/discover` 的追更/不感兴趣存全局 `localStorage`。
7. **分域部署（`NEXT_PUBLIC_API_BASE`）存在 12+ 处裸 `/api/...` 调用断链**：涉及 AI 选片/伴看/口味校准/纠错、弹幕读写、分享片单、追更推送、广告黑名单、报修反馈、一起看全部接口（见第 3 节定位）。
8. **AI 防剧透徽章与真实行为不符**：[`ai-tab.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/components/watch-sidebar/ai-tab.tsx#L228-L231) 始终宣称已防剧透锁定，实际未加「在看」时 `antiSpoiler` 为 `false`。
9. **多个已实现能力在 UI 失踪或失真**：
   - `notifySettings`（Telegram/Bark/企微）前端无任何配置界面，且 Telegram 推送绕过了 `HTTPS_PROXY`；
   - `volumeBoost`（音量放大）前端无任何开关；
   - 观影时长统计（[`library-stats-modal.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/components/library-stats-modal.tsx#L30-L79)）算法按 `episodeIndex * 40min` 拍脑袋估算，严重失真；
   - 睡眠定时结束/关闭时强制把 `video.volume` 设为 `1.0`（100% 音量）；
   - WebDAV 备份密码以明文保存在浏览器 `localStorage`（[`store.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/store.ts#L478-L482)）；
   - `source-monitor` 首轮巡检将 `.env` 源固化到 `draft.sources` 并设 `sourcesConfigured = true`，导致后续改 `.env DEFAULT_SOURCES` 失效。
10. **AI Token 用量统计永远为 0**：[`ai-relay.ts`](file:///D:/text1/agy/LibreTV/apps/api/src/lib/ai-relay.ts#L179) 与 `L260` 调用 `recordAiUsage(opts.userId)` 未传入任何 token 数。

### 5.3 架构与工程技术债务

11. **单文件 JSON 持久化扩展性债务**：`libretv-store.json` 混存系统配置与增长型用户同步数据（含 base64 影记截图），每次 `updateServerStore` 同步深拷贝并整库写盘；AI 每次对话触发 2 次整库同步写盘。
12. **前端超大文件与遗留死代码**：[`watch/page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/watch/page.tsx) 仍达 1,594 行、[`store.ts`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/store.ts) 1,231 行（含大量 v3 废弃客户端加源逻辑）、[`shorts/page.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/app/shorts/page.tsx) 1,213 行；`bangumi/calendar` 路由与相关文案已成半废弃态；本地残留 152 MB `docs/sources/tools/out` 与 2.88 MB `.legacy`。
13. **前端资源、Manifest 与运维配置债务**：5.61 MB 未压缩/未子集化 TTF 字体；`manifest.ts` 保留旧暗蓝黑 `#0b101a`；Nginx 图片缓存正则未兼容 `%3F` 编码查询串、直播/SSE 读超时仅 300s；Docker 无日志轮转与内存限制；`api` 硬依赖第三方 `:latest` 弹幕侧车；CI 未跑 Node 20 与 `npm run build`；全仓零前端组件测试与 E2E 测试。

---

## 6. 未来产品定位与发展愿景

### 6.1 面向长期演进的十个核心推演（含因果、条件、收益与代价）

1. **当前 LibreTV 距离一个成熟的私人影视平台还有多远？**
   - **判断**：距离「功能齐全」只差最后 15%，但距离「每天可靠、全家无脑用、三年不崩」还差 **一个“闭环硬化周期” + 一个“数据基座升级周期”**（大约 2–3 个大版本迭代）。
   - **依据**：当前已拥有极其丰富的横向功能面，但基础闭环存在裂痕（进度同步不触发、断源即死胡同、统计失真、青少年锁形同虚设、单文件 JSON 阻塞）。
   - **成立条件**：先停下来做“减法与闭环”，而不是继续往上堆新页面。

2. **如果持续开发半年、一年、两年，它可以发展成什么样子？**
   - **半年后（v4.5 稳定可靠版）**：所有现存断链修复、SQLite 轻量存储落位、统一影片详情与断源自动续播、真正后台追更推送、全端流畅无卡顿——达到「**我自己每天主力看片的首选平台**」。
   - **一年后（v5.0 家庭影院中心版）**：元数据统一归并（豆瓣/TMDB 实体化，消灭同片多卡和换源断历史）、家庭成员独立空间与真分级锁、私人 NAS/Alist/Emby 混合直出代理、在线字幕挂载、完善 PWA 与客厅 TV 遥控器体验——达到「**全家老小在手机/平板/电脑/电视都能无缝使用的私人流媒体中心**」。
   - **两年后（v6.0 智慧私有片库版）**：沉淀出个人/家庭的跨年观影档案（年度报告、影记画册、导演/系列图谱）、真正省心克制的 AI 选片与无剧透剧情回顾、低运维全自动备份与一键升级、可选原生壳（小米超级岛/TV 端）——成为一套「**可陪伴使用五年以上、数据 100% 握在自己手里的私人数字影院**」。

3. **哪些功能能够真正提升日常使用体验？**
   - **第一梯队（天天用、立竿见影）**：① 秒级可靠的跨设备进度/跳过标记同步；② 断源/删源一键自动迁移续播；③ 统一影片详情页（先看真简介/真评分/选源，不再点海报直接踢去搜索页）；④ 真正的后台定时追更推送；⑤ 播放源真实播放成功率与起播耗时评分（而不是只测 CMS 列表 API 延迟）。
   - **收益/代价**：改动中等，无重型外部依赖，但能把日常“烦躁点”直接清零。

4. **哪些功能是目前没有，但长期使用后大概率会需要的？**
   - ① **以“影片”而非“采集站 ID”为核心的统一片库与观影记录**（采集站活不过半年，你的片库和影记要活五年！）；
   - ② **在线字幕自动搜索与一键加载**（看美剧/日剧/外语冷门片，采集站常无硬字幕或画质好但没字幕）；
   - ③ **服务端定时全量快照备份与恢复**（一键导出/定时传 WebDAV/S3，换服务器 3 分钟无痛恢复）；
   - ④ **观影真实时长日志与年度回顾**（沉淀私人影院的情感归属感，类似简化版 Letterboxd）；
   - ⑤ **源站自动化治理与假 4K / 广告源评分降权**（减少管理员每周手工维护采集站的疲惫感）。

5. **哪些现有功能值得进一步深化？**
   - **聚合选源与播放器内核**：从“测接口速度”深化为“历史真实起播耗时 + 失败率 + 实测分辨率”的综合打分选源；深化「广告分片自动识别」与「按剧同步跳过标记」。
   - **私人片库与高光影记**：把 `/library` 打造成整个产品的情感核心——支持评分、短评、标签、按导演/年份/系列筛选，影记图片独立文件存储不拖慢主库。
   - **管理后台的“零维护”自动化**：让管理员每月只需花 5 分钟，而不是天天修源。

6. **哪些技术问题会随着项目发展逐渐成为瓶颈？**
   - ① **单文件 `libretv-store.json` 同步阻塞 I/O 与体积膨胀**（已验证，6–12 个月内必触及瓶颈）；
   - ② **数据模型绑定 `sourceKey + vodId`**（采集站频繁更换导致历史、片库、影记、分享片单大量变“死链”）；
   - ③ **无前端组件/E2E 测试导致的“修一处坏两处”回归陷阱**（v4.1 审计已亲历多次）；
   - ④ **5.61 MB 字体与未约束容器日志/内存**（长期挂在低配个人 VPS 上拖慢加载并耗尽磁盘）；
   - ⑤ **巨型状态文件（`store.ts`）与超长页面文件（`watch/page.tsx`、`shorts/page.tsx`）**导致 AI 辅助编程时上下文超载、容易改漏联动状态。

7. **哪些设计未来可能导致重复开发或高昂维护成本？**
   - ① **把同一类状态分散在 3 个存储层**：例如目前追更存在 `localStorage`（`/weekly`）、`IndexedDB`（`/library`）两处；偏好存在 `localStorage` 不云同步；未来每加一个设备端都要重写同步逻辑；
   - ② **过度绑定第三方易失效公共接口**（如未经抽象的 60s API、Bangumi、公共弹幕库、`logvar/danmu_api:latest`）：一旦上游变更或封锁，页面整块白屏或容器起不来；
   - ③ **重复造原生媒体服务器轮子**：若在 LibreTV 内部自己写 FFmpeg 实时硬件转码、刮削整套本地磁盘、做复杂 Samba/NFS 挂载，维护成本将呈指数级暴涨（已有成熟的 Emby / Jellyfin / Alist 可对接 API！）；
   - ④ **前端和后端 API 调用不收口**：散落 12 处裸 `fetch('/api/...')`，每次改鉴权或跨域都要全仓排查。

8. **哪些看起来很高级的功能实际上没有必要开发？**
   - 服务端 FFmpeg 实时视频转码集群、离线 BT/PT 下载器内嵌（应外部交给 qBittorrent/Aria2 + Alist/Emby）、AI 生成视频切片解说/配音、复杂社交广场/评论区/关注系统、多节点微服务/Redis/Kafka、自建复杂爬虫对抗加密站（TVBOX Spider 沙箱）。（详见第 17 节）

9. **在不商业化的前提下，项目能够达到怎样的产品完成度？**
   - 非商业化反而是**巨大优势**：没有广告位侵占、没有会员弹窗污染、没有流量留存 KPI 扭曲产品。只要克制聚焦，LibreTV 完全可以达到 **Apple TV 级视觉质感 + Infuse 级顺手播放体验 + 轻量版 Letterboxd 个人影记档案 + 私人化 AI 选片管家** 的作品级完成度——成为个人和家庭真正愿意连续使用 3–5 年的“传家宝”级自托管应用。

10. **如果由我长期负责这个项目，我会如何安排后续开发？**
    - **铁律一：先修断链再加新菜**（把同步、青少年锁、后台代理、字幕翻译、观影统计、缺失 UI 入口一次性补齐）；
    - **铁律二：先立骨架再填血肉**（把 `userSyncData` 迁出 JSON 到单文件 SQLite，把历史/片库向「规范影片实体 + 多源回退」演进，让你的数据不再随采集站死亡而作废）；
    - **铁律三：打磨每天都会点的 3 个核心页面**（首页发现、统一详情、播放页），宁可把 5 个高频流程打磨到丝滑，绝不再盲目新增低频一级导航页；
    - **铁律四：给 AI 编程套上“护栏”**（CI 补齐 `build` + 最小 Playwright 核心路径冒烟测试，让后续由 Claude Code / DeepSeek 持续迭代时不再反复踩回归坑）。

### 6.2 明确的产品定位宣言

> **LibreTV = 面向个人与家庭的“高审美、高可靠、数据自主”私人流媒体工作台**  
> —— 平时是打开即播、多端无缝接续、视觉如画廊般宁静的私人影院；向内连接家庭私有 NAS/媒体库与个人观影档案；向外聚合公网多源、跨站弹幕与克制实用的 AI 选片伴看；底层简单到一台 2C2G 小服务器一条 `docker compose` 可稳跑数年。

---

## 7. 候选功能全景图

基于当前代码现状，对 7 大方向进行现实落地评估与补充：

### 7.1 影视发现与内容管理
- **统一影片详情中心（核心缺口补齐）**：点击豆瓣/热榜/分类/周更任意海报，先打开**统一详情抽屉或详情页（`/title/[id]`）**，展示真实简介、导演/主演、年份评分、高清剧照、豆瓣/TMDB 关联信息，同时后台静默并发匹配已启用采集站源，匹配完成直接选源选集秒播——彻底消灭“点海报被踢去搜索页”的割裂感。
- **元数据补全与封面洗白（可选 TMDB API Key + 豆瓣兜底）**：在后台 `/admin` 提供可选免费 TMDB Key 配置（无 Key 时完全靠豆瓣+采集站降级），为搜索结果和片库补齐高清 16:9 剧照（解决 Hero 与「继续观看」用竖版海报裁剪难看的问题）、准确年份、系列合集（Collection）与演职员表。
- **演员/导演聚合检索**：点击导演/主演时，优先结合元数据列出其代表作列表，再点某作品搜源，解决采集站不索引演员名导致直搜 0 结果的问题。
- **真正打通的追剧与更新日历**：将 `/weekly` 的「追更」与 `/library` 的「在看」合二为一；新增服务端定时追更扫描器，新集入库后更新角标并推送通知。
- **跨源去重与实体归并**：历史/片库记录同时保留 `canonicalKey`（归一化片名+年份）与主选 `sourceKey`，实现同剧换源不产生重复记录、不丢影记与进度。

### 7.2 播放器深度优化
- **真实播放质量驱动的智能选源**：记录每个采集站在最近 N 次真实播放中的「首帧耗时、卡顿率、实测分辨率、失败率」，替代仅靠 `/api/detail` 接口延迟选源，实现真正意义上的“智能一键秒播”。
- **断源自动无感迁移续播**：历史记录或片库中的原源站失效/下架时，自动搜索其他健康源并按 `episode-align` 精准对齐集数和秒数续播。
- **站内多线路快捷切换**：在播放页工具栏直接暴露当前源站内备用线路（如 `m3u8-1 / m3u8-2`），无需弹出跨站换源大弹窗即可秒切。
- **广告分片 2.0 闭环**：点击「这段是广告」时，不仅跳过，还自动捕获 `hls.js` 当前正在播放分片的真实 host/URL 模式，供管理员在后台一键确认加入全局广告域名黑名单。
- **在线字幕检索与挂载**：除本地拖放 `.srt/.vtt/.ass` 外，通过服务端代理（可配置免费开源字幕源或 OpenSubtitles 个人 Key）按片名/集数一键搜挂外挂字幕；支持基础 `.ass` 位置/颜色样式解析。
- **全端一致的跳过标记与播放偏好**：将 `skipMarks`、弹幕外观与屏蔽词、常用倍速纳入账号云同步；修复睡眠定时音量恢复与找回 `volumeBoost` 开关。

### 7.3 AI 智能化能力（坚守“无 AI 仍 100% 好用”底线）
- **无 AI 降级能力验证**：**[已验证事实]** 当前所有核心链路（登录、浏览、搜索、详情、播放、弹幕、本地字幕、片库、直播、同步）均完全不依赖 AI；无 AI 时仅隐藏/提示 AI 入口。未来所有新增 AI 能力必须坚守此原则。
- **高真实价值 AI 能力（优先打磨）**：
  1. **修复并提速 AI 双语字幕翻译**：拆出独立 `subtitle_translate` 场景（放宽字符限制、按字符数动态分批、支持并发 2 批 + 取消 + 断点续翻 + 独立配额折算）。
  2. **“上一集/前情回顾”一键生成（强刚需）**：隔了一周重新点开追剧第 15 集忘了前面讲了什么，在播放页一键生成 150 字严格无剧透的“截至第 14 集前情提要”。
  3. **模糊记忆寻片 + 一键直搜闭环**：深化 `⌘K` 与首页无结果时的模糊描述找片（如“主角困在时间循环里的韩国悬疑片”），支持多轮追问缩小范围（“不对，是 2015 年后的，男主戴眼镜”），点选结果直达详情/聚合搜源。
  4. **真实 Token 成本与配额账本**：修复 SSE 流与非流式响应的 `usage.total_tokens` 采集，在 `/admin` 提供按成员/按场景/按中转站的真实成本观测。
- **低价值 AI 能力（克制不做）**：自动生成长篇影评水文、强行把首页推荐全交给大模型实时生成（慢、贵、易幻觉不存在的片名）。

### 7.4 多设备与家庭使用体验（严格区分平台能力边界）

> 下表严格遵循真实技术边界，**不虚构浏览器或 PWA 不具备的系统能力**。

| 能力项 | 浏览器原生能力（Web） | PWA 安装态能力（需补 SW） | 需原生壳/独立客户端（Capacitor / TV App） | 建议策略 |
|---|---|---|---|---|
| **跨设备进度/片库/偏好同步** | 完全支持（IndexedDB + `/api/sync`） | 同左，可配合周期性同步提示 | 同左 | **P0 必做（Web 全端通用）** |
| **系统锁屏/通知栏媒体控制 & 澎湃 OS 媒体超级岛** | 完全支持（Media Session API，需前台或系统允许后台音频播放） | 表现更像独立 App，无地址栏干扰 | 后台保活更稳定，不被浏览器标签回收 | **已具备基础，持续打磨封面与切集稳定性** |
| **下载进度环 / 追更开播的系统级澎湃 OS 焦点通知（超级岛）** | **不支持**（浏览器无权限发 `miui.focus.param`）；仅能做应用内顶部 `SuperIsland` 模拟胶囊 | **不支持**系统级焦点通知；仅在支持 Web Push 的浏览器上可发标准系统通知 | **必须原生 Android 插件**（接入小米焦点通知开放能力，且受小米包名/签名审核约束） | **现状保留 `NativeLiveActivityBridge` 契约即可，不投入重成本做未过审原生壳** |
| **手机遥控电脑/电视播放（局域网/同账号）** | **完全支持！** 基于现有 SSE 通道扩展“设备配对遥控”模式即可（比 DLNA 简单稳定 10 倍） | 极佳（桌面打开全屏看，手机当遥控器切集/调进度/发弹幕/搜下一部） | 无需原生 | **强烈推荐（极高性价比差异化体验）** |
| **AirPlay / 投屏（DLNA / Chromecast）** | 仅 Safari 支持 AirPlay（`webkitShowPlaybackTargetPicker`），部分 Chrome 支持 Remote Playback；**Web 无法发局域网 SSDP UDP 广播实现标准 DLNA** | 同左 | 真正稳定的 DLNA / Chromecast 投屏需原生 App 或服务端代理推流工具 | **诚实标注浏览器边界；优先用“手机遥控大屏浏览器”覆盖 90% 客厅场景** |
| **TV 端遥控器体验** | 支持方向键焦点导航 + 10-foot 简化布局（配合电视自带浏览器或开源 TV 壳） | 受限（多数国内电视无完整 PWA 支持） | 极致流畅的 Android TV / Apple TV 体验需原生壳或 ExoPlayer/AVPlayer | **中短期做好 Web TV 焦点模式 + 手机扫码登录/遥控；远期开放 API 供社区原生 TV 端对接** |
| **家庭成员空间与青少年分级锁** | 完全支持（服务端鉴权 + 内容强过滤 + 独立空间 + 家庭共享片单） | 同左 | 同左 | **P0 修复真青少年锁 + P2 家庭共享片单** |

### 7.5 个人影视中心
- **真实观影时长与年度影院报告**：记录增量播放会话（每累计观看 30s 记账一次），形成准确的日/月/年观影时长、偏好类型、深夜观影规律、最爱导演与高光影记回顾页（可生成精美 v5 纯白画廊长图卡片保存在本地）。
- **个人评分、短评与自定义标签**：升级 `/library` 条目，支持 1–10 分个人打分、观影日期、多刷次数记录、自定义标签（如“适合周末全家看”“二刷神作”）。
- **私有 NAS / Alist / Emby / Jellyfin 统一整合**：将私有资源从现在的“半成品文件平铺”升级为“支持服务端受控 Range 流代理 + 剧集折叠 + 可选对接现成 Emby/Jellyfin API 混合检索”。
- **完整的个人数据主权**：支持一键导出/导入全量个人数据（JSON + 影记图片打包），服务端定时加密快照备份至 WebDAV。

### 7.6 管理后台与系统维护
- **源站健康度与自动治理 2.0**：把巡检从“仅测 `ac=list`”升级为“结合真实用户播放反馈 + 定期抽检播放流 + 自动降权/恢复”，修复 `.env DEFAULT_SOURCES` 被首轮巡检冻结的问题。
- **后台真正生效的网络代理与诊断台**：修复 `proxyConfig.upstreamProxy`/`noProxy` 接入 `ssrf.ts`，并提供“网络诊断一键体检”（测直连/代理/豆瓣/弹幕侧车/AI 中转站延迟）。
- **服务端数据备份、迁移与运维仪表盘**：提供一键下载加密全库备份（附带迁移密钥提醒）、查看系统内存/缓存命中率/最近 100 条结构化错误日志、按 Tab 懒加载后台数据。

### 7.7 UI/UX 持续演进（严格恪守 `DESIGN.md` v5）
- **绝对不推翻的既定规范**：默认浅色纯净珍珠白画廊（`#F8F9FB -> #FFFFFF`）+ 哑光放映厅暗色（`.dark` `#141518`）、全端悬浮液态玻璃导航、琥珀金唯一评分点睛色、2:3 海报画面零贴纸、全仓零 Emoji。
- **需要精修的具体细节**：
  1. **字体瘦身**：将 5.61 MB `YeZiGongChangGuaiJiaoHei-2.ttf` 转为 `.woff2` 并按常用汉字（GB2312/通用规范汉字 3500–6500 字）子集化，体积可从 5.61 MB 压至 ~600 KB–1.2 MB（**[合理推断]**，需后续实测压缩比），彻底消除首屏大文件负担同时保留品牌字形灵魂。
  2. **补齐 PWA Manifest 主题色一致性**：将 `manifest.ts` 的 `#111111`/`#0b101a` 更新为 `#F8F9FB`，消除安装打开瞬间的暗黑闪屏。
  3. **移动端单手操作精修**：片库海报卡片补齐移动端可见的轻量「…」操作入口（不再隐藏在 `hover` 下）；播放页手机端选集与弹幕输入框增加拇指区热区优化。
  4. **无障碍与空/异常态统一**：统一全站卡片焦点环、屏幕阅读器 `aria-live` 状态播报、以及“断源/超时/未配置”的清晰一步自救按钮。

---

## 8. 创新功能与差异化能力

### 8.1 对标行业成熟产品：该学什么，绝不该学什么

| 参考产品 | 值得私人影视平台借鉴的精华 | 明确不适合当前 LibreTV 的部分 |
|---|---|---|
| **Apple TV+** | 极简画廊留白、大剧照焦点舞台、「Up Next（待播队列）」把在看与想看自然融合在首屏、克制的细节动效。 | 强绑定自家生态的 DRM 体系与大面积全屏自动播放预告视频（耗流量且拖慢 Web 性能）。 |
| **Netflix** | 极速起播体验、「跳过片头」单手零思考交互、播完片尾平滑衔接下一集/下一部、家庭成员切换（Profile Picker）。 | 复杂协同过滤推荐算法、A/B 测试自动换封面、为拉时长设计的自动预览噪音。 |
| **Infuse** | 极致的“打开即播”流畅感、自动精准匹配在线外挂字幕、多端秒级同步进度、清晰直观的画质/音轨/编码徽章。 | 本地重型解码引擎（受限于浏览器沙箱无法复制原生硬解，但可一键唤起 Infuse/PotPlayer/IINA 互补！）。 |
| **Plex / Emby / Jellyfin** | 规范的「影片/剧集/季/集」元数据树、私人媒体库管理、观影状态追踪、硬件转码与客户端生态。 | **不要把 LibreTV 改造成第二个 Jellyfin**：重复造本地磁盘全盘刮削 + FFmpeg 实时转码集群投入巨大；正确做法是**作为轻前端/聚合层直接桥接用户已有的 Emby/Jellyfin/Alist**！ |
| **Letterboxd** | 私人影单美学、星级/分数+短评+观影日期日记、优雅的年度统计与私人影迷归属感。 | 公开社交广场、关注粉丝流、热门影评点赞运营体系（偏离家庭私有定位）。 |

### 8.2 五项高价值原创差异化功能（专为自托管私人影院设计）

1. **「不死片单 / 断源无感自动迁移引擎」**
   - **真实痛点**：所有基于第三方采集站的聚合平台都有一个死穴——采集站平均寿命只有几个月，源一死，用户收藏半年的片单和追到一半的剧全变成 404 死链。
   - **创新设计**：历史、片库、片单、分享链接全部采用「**影片规范指纹（片名 + 年份 + 集数）优先，原 `sourceKey+vodId` 作缓存快捷方式**」的双锚点模型。原源失效时，点击「继续观看」自动后台并行检索当前健康源 + `episode-align` 对齐集数 + 精确恢复到原秒数，用户几乎无感。
   - **实现条件**：复用现有 `normalizeMediaTitle` + `episode-align` + `search` 接口，无需外部新基建，投入小但彻底解决行业最大痛点。

2. **「手机变身客厅遥控器（Web Remote Control）」**
   - **真实痛点**：很多人用旧笔记本、Mini PC、平板或投影仪浏览器连电视看片，每次切集、换源、搜下一部、开关弹幕都要起身摸鼠标键盘；而 Web 端又无法做可靠的 DLNA 投屏。
   - **创新设计**：复用现有 `party` SSE 实时通道架构，增加「**绑定主屏（遥控模式）**」：电视/电脑打开 `/watch` 或 `/remote-screen` 展示二维码，小米手机微信/浏览器扫码即变为极简纯白玻璃遥控板——支持切集、精准拖进度条、音量/倍速、一键换源、手机打字发弹幕、手机搜片直接推送到大屏开播！
   - **实现条件**：100% 纯 Web + 现有 SSE 通道，零原生 App 依赖，全平台通吃，家庭客厅体验直接跨代跃升。

3. **「全家人共享片头片尾跳过库（Family Skip Crowdsourcing）」**
   - **真实痛点**：家里 A 在电脑上追《庆余年》标好了片头 92 秒、片尾 115 秒；晚上 B 在手机上看同一部剧，还要手动再标一遍。
   - **创新设计**：将 `skipMarks` 从仅本地 `localStorage` 升级为「个人标记 + 站点级按剧名共享（可选自动采纳）」。家里只要有一个人标好某部剧的片头片尾或中段广告，全家所有设备看这部剧都能自动享受精准跳过。
   - **实现条件**：SQLite 新增 `skip_marks` 表，几十行代码即可闭环。

4. **「追剧前情提要（Anti-Spoiler Recap）」**
   - **真实痛点**：周更剧或隔了一两周续看长剧时，常常忘记上一集停在哪、人物谁是谁；直接上网搜剧情极易被剧透大结局。
   - **创新设计**：当系统检测到你距离上次看同一部剧已超过 3 天（或手动点击），播放页侧栏提供「**回顾至第 X-1 集前情**」一键按钮，AI 严格锁定在 `episode - 1` 之前生成 150 字人物关系与悬念提醒。
   - **实现条件**：基于现有已锁定的 `ai-prompts.ts` 增加场景模板即可，无 AI 时自动隐藏不打扰。

5. **「家庭共赏待播队列（Up Next / 今晚看什么）」**
   - **真实痛点**：家人周末想一起看电影，经常在几百个海报里刷半小时决定不了看哪部。
   - **创新设计**：基于多账号家庭空间，支持创建一个「家庭共享想看池（今晚片单）」，每个人平时看到好片都可以丢进去；周末点开「今晚看什么」支持按时长（<2h）、题材筛选或让全家投票/随机抽签，并直接一键投送大屏播放。
   - **实现条件**：在现有 `collections` 基础上增加 `scope: 'private' | 'family'` 字段即可落地。

---

## 9. 多路线发展推演与对比

在不商业化的前提下，推演三条不同侧重点的中长期发展路线：

### 路线 A：精致轻量型（“极速可靠的私人看片神器”）
- **核心理念**：做减法、极致流畅、极低资源占用（512MB–1GB 内存稳跑）、几乎零维护。
- **最终产品形态**：纯净画廊浏览 + 极速搜播 + 顶级 Web 播放器 + 精准多端进度同步 + 精简后台；**剥离或冻结**低频重模块（如短剧、多屏直播、私有 NAS 刮削、复杂 AI 对话）。
- **核心功能**：修复 P0 断链、字体瘦身、SQLite 存储、统一详情抽屉、断源无感续播、后台追更推送、手机遥控大屏。

### 路线 B：全能私人影视中心型（“家庭多端数字影院中枢”）
- **核心理念**：成为家庭唯一的影视统一入口，把在线聚合、个人片库档案、家庭空间、本地/NAS 私有资源（Alist/WebDAV/Emby/Jellyfin 桥接）、多设备协同整合在一起。
- **最终产品形态**：全套个人/家庭影院系统——规范化影片实体与元数据补全、真青少年分级锁、家庭共享片单、在线字幕库、私有媒体库代理直播、完整年度观影档案、TV/平板/手机/PC 一致体验与自动备份体系。

### 路线 C：AI 智能影视平台型（“懂你口味的 AI 观影管家”）
- **核心理念**：把 AI 深度融入找片、选片、伴看、理解剧情、自动整理片库全流程。
- **最终产品形态**：多轮对话式选片工作台、AI 自动识别剧情脉络与人物图谱、实时双语 AI 字幕翻译、AI 自动生成个人/家庭观影画像与每日推荐语、AI 驱动的采集源与广告分片智能治理。

### 三条路线十维横向对比

| 评估维度 | 路线 A：精致轻量型 | 路线 B：全能私人影视中心型 | 路线 C：AI 智能影视平台型 |
|---|---|---|---|
| **最终产品形态** | 极速干净的多源在线播放器 | 家庭全场景私人影院中枢（在线+私有+档案） | 强智能交互的 AI 观影助手平台 |
| **核心功能聚焦** | 搜播速度、播放流畅、同步可靠、低维护 | 实体片库、统一详情、多端/家庭协同、NAS/Emby 混合、字幕/统计 | 对话选片、前情回顾、AI 字幕、口味理解、智能治理 |
| **技术要求** | 低-中（SQLite + 前端精修 + 测试补齐） | 中-高（SQLite + 元数据聚合 + 私有流代理 + 多端适配） | 中-高（稳定低价 LLM 中转 + 长上下文/结构化输出治理 + 缓存降本） |
| **相对开发工作量** | **小**（约 1x 基线） | **中大**（约 2.2x 基线） | **中**（约 1.6x 基线，但调优提示词与防幻觉耗时） |
| **服务器资源需求** | 极低（1C1G VPS 即可流畅运行） | 低-中（2C2G 推荐；仅流代理不转码，内存可控） | 低服务器资源，但**持续产生外部 AI API Token 费用** |
| **长期维护成本** | **极低**（结构精简，上游依赖少） | **中**（需维护元数据接口、私有源协议与多端兼容性） | **中高**（模型更新、中转站稳定性、Token 成本波动、幻觉问题） |
| **日常使用体验** | 极快、极稳、零干扰，但长期资料沉淀较浅 | 全家最实用、越用越有资产感、覆盖在线与私有 | 新鲜感强、特定场景（模糊找片/外语字幕）惊艳，但高频看片时 AI 并非主角 |
| **潜在风险** | 功能面收缩可能舍弃你已投入心血的片库/NAS/AI 特色 | 范围失控容易重蹈“贪多求全、细节粗糙”的覆辙 | 依赖外部付费 API，中转站挂了核心亮点立刻暗淡，且容易做成华而不实的聊天框 |
| **可持续发展能力** | 极强（放着半年不更新也能稳跑） | 强（只要坚持“桥接 NAS 而非自研转码”，可演进 3–5 年） | 中（高度受限于个人 API 预算与模型生态变动） |
| **与现有项目匹配度** | 中高（需主动做减法，会浪费已有片库/AI/家庭底座） | **极高**（LibreTV 现有 80% 骨架正是朝此方向搭建的） | 中（现有 AI 底座已很安全克制，但项目核心价值本质仍是“看片体验”） |

---

## 10. 推荐发展路线及取舍依据

### 推荐选择：**以「路线 B（私人影视中心）」为骨，吸收「路线 A（精致轻量与零维护原则）」为魂，精选「路线 C（3 个真刚需 AI 能力）」作翼的克制融合路线（简称“B+ 稳健演进路线”）**

### 明确取舍依据（为什么这样选，以及“绝不合并所有功能”的红线）

1. **为什么以路线 B 为主干？**
   - 现有代码已经投入大量工程构建了多账号家庭空间、我的片库（五态+影记+片单）、私有源框架、后台统一治理、多端悬浮导航与直播。如果硬退回路线 A 砍掉这些模块，反而造成沉没成本；而顺着路线 B 把这些“半成品闭环”打磨扎实，收益最高。
2. **为什么必须用路线 A 的纪律约束路线 B？**
   - 本次源码审计最痛的教训就是：**“铺了 30 个功能，但最核心的跨端同步、青少年锁、后台代理、字幕翻译却有致命断链”**。因此必须把路线 A 的**稳定性、性能、低资源占用（绝不自研重型转码/刮削）、少而精 UI** 设为一票否决红线：前两个阶段只修断链与核心看片链路，**严禁在底座稳固前开新战线**。
3. **为什么只取路线 C 的 3 项能力？**
   - 私人影院的本质是**流畅看片与沉淀片库**，AI 只能做润滑剂而非主角。只保留和深化真正不可替代且低频低成本的 3 项 AI 场景：**① 模糊记忆找片 ② 外语字幕 AI 翻译 ③ 追剧防剧透前情回顾**；绝不做高成本、高幻觉的“AI 全站驱动”。
4. **明确取舍边界**：
   - **保留并深化**：发现/统一详情、聚合搜播、核心播放器、实体化片库/影记、家庭空间与真青少年锁、后台主动追更、手机遥控大屏、SQLite 存储与一键备份。
   - **维持现状/仅修 Bug，不再大投入扩功能**：短剧专场 `/shorts`、IPTV 多屏直播 `/live`、一起看 `party`、浏览器端大文件批量下载。
   - **彻底放弃**：服务端 FFmpeg 实时转码、自研本地磁盘媒体刮削器、原生 iOS/Android 独立客户端重写、TVBOX Spider 沙箱。

---

## 11. 技术演进与潜在风险

| 潜在风险 | 触发条件 | 影响范围 | 发生可能性 | 建议措施 | 介入时机 |
|---|---|---|---|---|---|
| **单文件 `libretv-store.json` 膨胀与主线程阻塞** | 多成员持续使用 6–12 个月，积累上百条带 base64 截帧的影记与无上限 `progress` 表；AI 调用与同步触发频繁同步 `writeFileSync`。 | 全站登录、同步、AI 对话与后台保存出现明显卡顿甚至超时。 | **高** | 短期：为 `progress` 加清理策略与防抖合并写盘，限制影记截图体积。中期：引入轻量单文件 SQLite（如 `better-sqlite3` 或 Node 22+ 原生 `node:sqlite`）存放用户同步/统计/监控历史，影记截图单独存 `data/uploads/`，JSON 仅留低频配置或全量迁入 SQLite。 | **短期止血（阶段一）+ 中期迁移（阶段三）** |
| **采集站大面积失效/换域名导致片库与历史成死链** | 第三方免费 Apple CMS 站关停、换域名、或管理员清理旧源。 | 用户「继续观看」、片库、自定义片单、分享链接点开全部报「点播源不存在」。 | **极高** | 引入「影片规范指纹 + 断源自动聚合换源续播」；片库与历史保留规范标题、年份与已看集数，断源后一键自动切到健康源并对齐集数秒数。 | **阶段二（核心体验完善）** |
| **多设备同步冲突与数据误删复活** | 用户在手机与电脑交替看同一部剧、或在 A 设备清空历史/删片库后打开 B 设备。 | 进度倒退、已删记录死灰复燃、`progress` 无限增长。 | **高** | 补全播放暂停/离页/节流云同步；给 `progress` 表加入墓碑机制与按集数/时间窗口裁剪；在进度同步上对同一集的播放进度采用“最新时间戳优先 + 播完清零优先”策略。 | **阶段一（P0 必修）** |
| **豆瓣 / 60s API / 公共弹幕侧车上游失效或限流** | 豆瓣反爬升级、60s 公共实例限流、Docker Hub 拉不到 `logvar/danmu_api:latest` 或上游弹幕站封锁。 | 首页推荐空白、弹幕 0 条、甚至 `docker compose up` 启动失败。 | **高** | 解除 `api` 对 `danmu-api` 的硬 `depends_on` 依赖并锁定侧车镜像版本号；强化首页 SWR 磁盘兜底缓存（上游挂掉时仍能展示最近一次成功缓存的榜单）；后台提供自建 60s / TMDB / 弹幕源清晰健康诊断与备用切换。 | **阶段一（解耦容器）+ 阶段二（磁盘兜底缓存）** |
| **Docker 容器日志撑爆个人小 VPS 磁盘** | 长期 24×7 运行，Hono `logger()` + Nginx access log 对每个 HLS `.ts` 分片和封面代理请求全量输出 stdout，无轮转限制。 | 宿主机磁盘 100% 满，导致 `libretv-store.json` 写盘失败、容器崩溃甚至数据损坏。 | **极高** | 在 `docker-compose.yml` 全容器加入 `logging: { driver: json-file, options: { max-size: "20m", max-file: "3" } }` 与合理内存上限；Hono 生产日志降噪（跳过 `/api/health` 与高频图片/分片成功日志）。 | **阶段一（立即可做）** |
| **前端 UI 回归反复复发（AI 迭代副作用）** | 持续借助 AI 编程工具大范围修改前端页面与组件，但全仓缺乏前端渲染测试与 E2E 冒烟测试。 | 出现类似 v4.1 的播放器遮挡、移动端导航溢出、死开关、跨页断链，直到人工肉眼发现。 | **高** | CI 补齐 `npm run build` 与 Node 20 运行线；引入轻量 Playwright 核心冒烟套件（覆盖登录、首页、搜索、详情、播放页基本渲染、移动端视口无溢出、管理后台加载），每次大改动自动验收。 | **阶段一（CI 补 build）+ 阶段六（E2E 守卫）** |
| **敏感凭据泄露与密钥迁移丢失** | WebDAV 密码明文存前端 `localStorage`；管理员迁移服务器忘迁 `.env` 的 `PASSWORD`/`PROXY_SECRET` 导致加密字段全部无法解密。 | 浏览器 XSS 风险暴露网盘密码；跨机迁移后所有 AI Key 与私有源密钥报废。 | **中** | WebDAV 凭据改由服务端加密保存（或仅会话期不落盘）；后台新增「迁移指南与一键加密导出包」+ 显式提醒密钥绑定关系；规范备份恢复校验流程。 | **阶段三 / 阶段六** |
| **前后端耦合与巨型文件导致维护效率下滑** | `watch/page.tsx`（1594 行）、`store.ts`（1231 行）、`shorts/page.tsx`（1213 行）继续膨胀，且 12+ 处绕过 `client-api.ts` 裸发请求。 | AI 修改一处漏掉三处、分域部署不可用、状态管理难以推理。 | **中高** | 制定硬规则：禁止新增任何裸 `fetch('/api/...')`，全部收口至 `client-api.ts`；清理 `store.ts` 内 v3 废弃客户端加源逻辑；拆解 `watch/page.tsx` 工具栏与业务状态。 | **阶段一 & 阶段二** |
| **AI 中转站异常或 Token 费用失控** | 字幕翻译高频调用、家庭成员反复触发 AI 或中转站限流/涨价。 | 预算超支或 AI 场景报错影响情绪。 | **中** | 补齐真实 Token 统计与“按日调用次数 + 按日 Token 双限额”；字幕翻译与前情回顾做好本地/服务端缓存避免同一部剧重复花钱；无 AI 时优雅隐藏入口。 | **阶段四** |
| **长期无人维护时的“自我退化”** | 站主忙碌数月不登录后台，源站逐个老化、订阅链接失效、缓存过期。 | 家人打开搜不出片或全是坏源。 | **高** | 强化源站自动巡检与订阅定时自动刷新（当前订阅自动刷新需验证是否真正有后端定时任务，而非仅后台手动点刷新）；异常率超阈值时主动给管理员发一条 Bark/TG 运维告警。 | **阶段六** |

---

## 12. 功能价值及优先级矩阵

> 维度标准：用户价值（高/中/低）、使用频率（极高/高/中/低）、开发难度（低/中/高）、维护成本（低/中/高）、优先级（`P0` / `P1` / `P2` / `P3` / `暂缓` / `不建议开发`）。所有工作量均为**相对工作量（S / M / L / XL）**，不编造精确工期。

| 功能名称 | 用户价值 | 使用频率 | 开发难度 | 维护成本 | 前置依赖 | 优先级 | 建议阶段 |
|---|---|---|---|---|---|---|---|
| **修复跨设备进度/历史自动同步闭环 + `progress` 墓碑与裁剪** | 极高 | 极高 | 低 | 低 | 无 | **P0** | 阶段一 |
| **修复 `teenMode` 青少年分级锁前后端真拦截** | 高（家庭刚需） | 高 | 低 | 低 | 无 | **P0** | 阶段一 |
| **修复后台 `proxyConfig` 代理配置生效 + Telegram 走代理** | 高 | 中 | 低 | 低 | 无 | **P0** | 阶段一 |
| **修复 AI 字幕翻译 600 字截断 Bug 与独立场景分批** | 高 | 中 | 低 | 低 | 无 | **P0** | 阶段一 |
| **统一收口 12+ 处裸 `fetch('/api/')` 至 `client-api` + 修复多账号串户/无痕漏检** | 高 | 高 | 低 | 低 | 无 | **P0** | 阶段一 |
| **运维止血：容器日志轮转/内存限制、解耦 `danmu-api` 强依赖、CI 补 `build` 与 Node 20** | 高 | 持续 | 低 | 极低 | 无 | **P0** | 阶段一 |
| **高频小缺陷打包修复（睡眠定时音量、AI 防剧透徽章、`volumeBoost` 开关、`manifest` 配色、巡检冻结 `.env`）** | 中高 | 高 | 低 | 低 | 无 | **P0** | 阶段一 |
| **统一影片详情抽屉/页 + 首页 Hero 真简介与真「一键秒播」** | 极高 | 极高 | 中 | 低 | 阶段一 | **P1** | 阶段二 |
| **断源/删源无感自动迁移续播（双锚点影片定位）** | 极高 | 高 | 中 | 低 | 阶段一 | **P1** | 阶段二 |
| **播放源真实质量评分（首帧耗时/成功率/实测分辨率）+ 站内备用线路快切** | 极高 | 极高 | 中 | 低 | 阶段一 | **P1** | 阶段二 |
| **打通 `/weekly` 追更与 `/library` 「在看」+ 服务端定时主动追更推送** | 高 | 高 | 中 | 低 | 阶段一 | **P1** | 阶段二 |
| **全端同步个人偏好（`skipMarks`、弹幕外观、直播收藏、负反馈）+ 家庭共享片头片尾** | 高 | 高 | 低-中 | 低 | 阶段一 | **P1** | 阶段二 |
| **字体子集化转 `.woff2`（5.61MB -> ~1MB）+ 清理 `store.ts`/Bangumi 死代码与过期文档** | 高 | 极高 | 低 | 极低 | 无 | **P1** | 阶段二 |
| **存储层升级：高频同步/统计/监控数据迁入单文件 SQLite + 影记截帧独立文件存储** | 高（长期基石） | 持续 | 中 | 低 | 阶段一 | **P1** | 阶段三 |
| **真实观影时长会话记录 + 个人评分/短评/标签 + 年度观影报告** | 高 | 中高 | 中 | 低 | SQLite 存储 | **P1** | 阶段三 |
| **家庭共享片单（“今晚看什么”）+ 移动端触屏操作精修** | 中高 | 中 | 低-中 | 低 | SQLite 存储 | **P2** | 阶段三 |
| **手机变身客厅大屏遥控器（复用 SSE 通道）** | 高（差异化） | 中高 | 中 | 低 | 阶段一 | **P1** | 阶段三 |
| **可选 TMDB/豆瓣元数据补全（高清 16:9 剧照、演职员表、真实系列宇宙串联）** | 高 | 高 | 中 | 中 | 统一详情中心 | **P2** | 阶段三 |
| **在线字幕自动搜索与一键挂载（OpenSubtitles 等开源/个人 Key 接口）** | 高 | 中 | 中 | 中 | 阶段二 | **P2** | 阶段四 |
| **AI 防剧透“上一集前情回顾” + 多轮模糊寻片 + 真实 Token 成本账本** | 中高 | 中 | 低-中 | 低 | 阶段一 + SQLite | **P2** | 阶段四 |
| **广告分片 2.0 真实闭环（自动提取当前分片 host 上报核准）** | 中高 | 中 | 低-中 | 低 | 阶段二 | **P2** | 阶段四 |
| **私有 NAS / Alist / WebDAV 网关重构（受控 Range 代理流 + 递归/剧集聚合）** | 高（NAS 用户） | 中 | 高 | 中 | SQLite 存储 | **P2** | 阶段五 |
| **可选 Emby / Jellyfin API 混合源桥接（免重复造转码轮子）** | 高（NAS 用户） | 中 | 中 | 中 | 私有源网关 | **P2** | 阶段五 |
| **TV 端 10-foot 焦点体验精修 + 轻量 PWA Service Worker（静态壳缓存）** | 中 | 中 | 中 | 中 | 阶段三 | **P3** | 阶段五 |
| **服务端定时加密备份（本地轮转 + 推送 WebDAV）+ 后台一键恢复 + 运维告警** | 高（防丢数据） | 低（关键时刻救命） | 中 | 低 | SQLite 存储 | **P1** | 阶段六 |
| **Playwright 核心主路径 E2E 冒烟 + 关键组件测试守卫** | 高（提效防回归） | 持续 | 中 | 低 | 阶段一 | **P1** | 阶段六 |
| **Android Capacitor 原生壳与小米系统级焦点通知插件** | 中 | 低 | 高 | 高 | 阶段三 | **暂缓** | 远期观察 |
| **服务端 FFmpeg 实时硬件转码 / 本地磁盘全盘刮削器 / TVBOX Spider 沙箱 / 商业化功能** | 低/偏离定位 | 低 | 极高 | 极高 | — | **不建议开发** | — |

---

## 13. 分阶段开发路线图

结合项目真实状况，设计 **6 个结构紧凑、每阶段可独立发布上线验收** 的演进阶段：

```mermaid
flowchart LR
  S1["阶段一（v4.2）\n止血修复与基础硬化"] --> S2["阶段二（v4.3）\n核心观影体验跃升"]
  S2 --> S3["阶段三（v5.0）\nSQLite 底座与家庭多端中心"]
  S3 --> S4["阶段四（v5.1）\n务实 AI 与外挂字幕深化"]
  S3 --> S5["阶段五（v5.2）\n私有 NAS / Emby 融合与大屏"]
  S4 --> S6["阶段六（v5.5）\n自动化质量与长期无人值守"]
  S5 --> S6
```

### 阶段一（v4.2）：现有问题修复与基础稳定（止血期）

- **阶段目标**：彻底清零本次审计发现的 P0 断链与运维隐患，让现有宣称的所有功能真正可用、安全且不会把小 VPS 跑崩。
- **当前存在的问题**：跨端进度不同步、`progress` 复活膨胀、`teenMode` 仅展示无拦截、后台代理配置死写、AI 字幕 600 字截断、多账号串户、12+ 处裸 `/api/` 请求、睡眠定时 100% 音量、防剧透徽章失真、无容器日志轮转、硬依赖 `danmu-api`、CI 缺 Node 20 与 `build`。
- **计划开发的功能与任务拆解**：
  - `[串行 T1.1]` 同步引擎闭环：在播放暂停、进度节流（如每 30s）、切集、`visibilitychange`/`pagehide` 触发 `scheduleSync`；取消 `scheduleIdleSync` 同会话单次锁死改为最小间隔冷却；给 `progress` 补齐墓碑与数量/时长裁剪上限。
  - `[并行 T1.2]` 安全与权限真闭环：在 `/api/search`、`/api/detail`、`/api/weekly`、`/api/anime` 及前端设置页基于 `session.teenMode` 强制锁死成人内容过滤与隐藏 18+ 源；修复 `discover` / `command-palette` 的 `profileId` 隔离与 `incognitoMode` 校验；补齐 `command-palette` 检索 `db.library`。
  - `[并行 T1.3]` 后端代理与 AI 字幕修复：让 `ssrf.ts` 优先读取 `server-store.proxyConfig`（回落 `.env`），Telegram 通知走代理通道；为 AI 字幕翻译新增 `subtitle_translate` 场景（独立字符上限与按字符动态分批）；修复 `source-monitor` 首轮巡检冻结 `.env DEFAULT_SOURCES` 的问题。
  - `[并行 T1.4]` 前端统一收口与遗漏修复：将全站 12+ 处裸 `fetch('/api/...')` 全部迁移至 `apiPath()` + `credentials: 'include'`；修复睡眠定时恢复原音量、修复 `ai-tab` 防剧透真实开关与徽章一致、补回 `volumeBoost` 开关、同步 `manifest.ts` 至 v5 配色、清理 WebDAV 明文密码默认落盘隐患（改为仅本次使用或后端加密存）。
  - `[并行 T1.5]` 容器运维与 CI 加固：`docker-compose.yml` 补全全部容器日志轮转与内存上限、将 `danmu-api` 改为可选 Profile 或取消 `api` 对其硬启动依赖并锁版本；Nginx 放宽 `/api/live/stream` 超时并修正图片缓存正则支持 `%3F`；CI 矩阵补齐 Node 20 与 `npm run build`。
  - `[并行 T1.6]` 门禁保留项第一批收口（`L-02` + `U-07` + `U-04` + 单测 DNS 提速）：
    - `L-02`：未登录访问 `/api/status` 时剥离 `defaultSources` / `defaultLiveSources` / `defaultSubscriptions` / `vodSources` / `liveSources` / `privateSources` / `adBlacklist`（防匿名暴露源 URL），并确保登录/注册成功回调先失效重拉 `STATUS_QUERY_KEY` 再执行 `applyEnvPresets`；
    - `U-07`：下线无前端调用且存在权限/外发隐患的 `/api/source/test` 与 `/api/publish`（含 `client-api.ts` 死方法），并按确认结果决定同步清理 `/api/bangumi/calendar`；
    - `U-04`：删除零引用的 `page-transition.tsx` 与 `spring-drawer.tsx` 及 `motion/index.ts` 导出；
    - 测试提速：为 `apps/api/src/routes/search/route.test.ts` 补 `node:dns/promises` mock 与 `clearDnsCache()`，消除 28 次真实外网 DNS 解析（~12s -> <0.1s）。
  - `[串行收尾 T1.7]` 依赖下沉与镜像实测（`A-04`）：将根 `package.json` 的运行时 `dependencies` 拆分下沉至 `apps/api/package.json` 与 `apps/web/package.json`，同步调整 `Dockerfile.api` / `Dockerfile.web` 实现按工作区精准安装，并以双镜像实测构建与容器冒烟启动作为独立门禁验收。
- **涉及的现有模块**：`apps/web/src/app/{watch,discover,library,page,manifest}.*`、`apps/web/src/components/{command-palette,source-manager,watch/*,watch-sidebar/*}`、`apps/web/src/lib/{sync-client,db,client-api,party-client,subtitle}.ts`、`packages/shared/src/{sync,sync-dto}.ts`、`apps/api/src/lib/{ssrf,ai-prompts,source-monitor}.ts`、`apps/api/src/routes/{search,detail,weekly,anime,notify,sync}/*`、`docker-compose.yml`、`deploy/nginx.conf`、`.github/workflows/ci.yml`。
- **前置依赖**：无（立即可执行）。
- **技术实现思路**：纯最小必要修复，不改动持久化文件格式与页面主路由，保持 100% 向下兼容。
- **开发难度**：低–中 | **相对工作量**：M（约 2–3 个 Claude Code 施工批次）。
- **风险与兼容性**：`SyncTableName` 扩展 `'progress'` 需确保旧客户端上传无 `progress` 墓碑时平滑兼容。
- **测试方案**：每条修复强制附带对应 Vitest 单测（同步离页/墓碑、`teenMode` 路由拦截、`proxyConfig` 生效、字幕动态分批不截断、睡眠定时音量还原）。
- **验收标准 & 阶段完成标志**：`typecheck` / `test` / `lint` / `build` 全部绿灯；双设备登录实测「电脑看 3 分钟暂停关闭 -> 手机打开首页继续观看」准确同步；`teenMode` 成员抓包传 `filterAdult: false` 仍被后端拦截；分域模式下所有功能无 401/404。

---

### 阶段二（v4.3）：核心观影体验跃升（高频打磨期）

- **阶段目标**：彻底消灭“浏览→搜片→选源→续播”的日常割裂感，大幅提升首屏加载速度与播放成功率。
- **当前存在的问题**：点豆瓣/热榜卡片直接踢去搜索页；Hero「立即播放」和「切换片源」重复且无真简介；原采集站失效后历史记录成死胡同；选源只看接口延迟不看实际播流表现；`/weekly` 追更与 `/library` 割裂且无服务端主动推送；5.61 MB 字体过重；`skipMarks` 与偏好不跨端同步。
- **计划开发的功能与任务拆解**：
  - `[串行 T2.1]` 统一影片详情体验与 Hero 升级：为豆瓣/热榜/分类/周更卡片提供统一的「即时详情抽屉（或 `/title` 路由）」，展示真实简介/演职员/评分，后台静默聚合采集站源，源就绪即刻可选集开播；首页 Hero 接入真实简介与真正的一键并行测速秒播。
  - `[串行 T2.2]` 断源无感自动迁移续播：历史与片库保留规范标题+年份双锚点；当原 `sourceKey` 失效或无剧集时，播放页自动提示并一键检索当前健康源、`episode-align` 对齐集数、保留原秒数无缝续播。
  - `[并行 T2.3]` 智能选源 2.0 & 站内线路快切：记录源站近 7 天真实播放成功率/起播耗时/实测分辨率权重，升级智能排序；播放页主画布工具栏增加同源站内多条 `playRoutes` 一键快切。
  - `[并行 T2.4]` 追更体系统一与服务端主动推送：合并 `/weekly` 追更到 `library(watching)`；在服务端增加低频定时追更巡检器，并将 Telegram/Bark/企微凭据迁至服务端加密配置（补充个人/后台配置 UI），发现新集主动推送且支持点击直达新集。
  - `[并行 T2.5]` 个人偏好云同步与家庭共享片头片尾：将 `skipMarks`、弹幕外观/屏蔽词、常用倍速、直播收藏、负反馈并入云同步；提供“站点/家庭共享片头片尾跳过库”选项。
  - `[并行 T2.6]` 性能与代码瘦身（含 `U-06`）：字体转子集 `.woff2`（降体积 75%+）；执行 `U-06` —— 将 `apps/web/src/lib/store.ts` 的 `persist.version` 升至 `v11`，在 `migrate()` 中优雅剥离老用户 `localStorage` 里的 `customAPIs`/`subscriptions`/`liveSubscriptions`/`envSubsSeen`/`doubanCategories` 历史 v3 键（保留全部有效个人偏好并附带老快照升级单测），同步清理运行时死逻辑与过期文档；后台 `/admin` 改为按当前 Tab 懒加载而非一次发 9 个请求。
- **涉及的现有模块**：`apps/web/src/components/{hero-showcase,douban-section,detail-modal,switch-source,source-manager}.tsx`、`apps/web/src/app/{page,discover,weekly,watch,library,admin}/page.tsx`、`apps/web/src/lib/store.ts`、`apps/api/src/lib/{source-monitor,server-store/*}.ts`、`apps/api/src/routes/notify/route.ts`。
- **前置依赖**：阶段一（同步闭环与接口收口完成）。
- **技术实现思路**：以“减少点击次数与消除等待黑洞”为核心，复用现有聚合搜索与 `episode-align` 能力。
- **开发难度**：中 | **相对工作量**：L。
- **风险与兼容性**：旧版 `localStorage` 中的 `libretv-followed-shows` 和 `skipMarks` 需提供一次性的自动静默迁移到新结构，避免老用户丢失已标数据。
- **测试方案**：双锚点断源匹配算法单测、偏好合并单测、服务端追更定时器防重复推送单测、字体加载与首屏网络体积实测对比。
- **验收标准 & 阶段完成标志**：从首页看到想看的片到出画面点击次数 ≤ 2 步；人为删除某在看剧集的采集源后，点继续观看可 1 次点击自动迁移到可用源并落在原集原秒；浏览器完全关闭状态下，剧集更新后手机收到 Bark/TG 推送。

---

### 阶段三（v5.0）：存储底座升级、个人影院中心与家庭协同

- **阶段目标**：解决单文件 JSON 长期瓶颈，把 LibreTV 真正打造成家庭多人长期沉淀观影资产的中心，并打通手机遥控大屏体验。
- **当前存在的问题**：全用户同步数据与 base64 影记塞在单文件 JSON 同步写盘；观影时长统计严重失真；缺乏规范化影片元数据（高清横版剧照、完整系列关联）；家庭成员缺乏共享片单；无客厅手机遥控能力；移动端片库卡片操作隐藏在 `hover` 下。
- **计划开发的功能与任务拆解**：
  - `[串行 T3.1]` 轻量单文件 SQLite 存储层落位：在 `apps/api` 引入 SQLite（`data/libretv.db`，开启 WAL 模式），将高频写入与增长型数据（`user_sync_history / progress / library / collections / bookmarks / watch_sessions / source_monitor_history / ai_usage_logs`）从 `libretv-store.json` 平滑迁移至 SQLite；高光影记截帧图片落盘至 `data/media/bookmarks/<userId>/<id>.jpg` 并经鉴权接口返回；启动时自动检测旧 JSON 并无损一次性迁移，保留原 JSON 备份。
  - `[并行 T3.2]` 真实观影统计、影迷档案与家庭共享片单：新增增量观影时长记录（`watch_sessions`，每播放 30s 累计）；重构统计面板与「年度/月度观影报告」；支持个人 1–10 分评分、短评、自定义标签、移动端常驻轻操作菜单；支持将自定义片单标记为「家庭共享（今晚看什么）」。
  - `[并行 T3.3]` 手机变身客厅大屏遥控器：基于现有 SSE 通道新增 `/api/remote/*`（配对码/扫码绑定、主屏播放状态上报、手机端遥控指令：播/停/拖进度/调音量/切集/换源/搜片推播/发弹幕），手机端提供遵循 v5 规范的极简纯白/暗夜遥控界面。
  - `[并行 T3.4]` 可选元数据增强（TMDB / 豆瓣）：后台支持选配免费 TMDB API Key（带服务端持久化 SQLite 缓存，不配则完全降级豆瓣），为热门与片库影片补全高清 16:9 背景剧照、演职员作品列表、以及**真正的系列宇宙串联**（Collection 级前后部关联）。
- **涉及的现有模块**：`apps/api/src/lib/server-store/*`（新增 `db-sqlite.ts` 与迁移器）、`apps/api/src/routes/{sync,party,share,admin}/*`、`apps/web/src/app/{library,watch}/page.tsx`、`apps/web/src/components/{library-stats-modal,detail-modal,handoff-popover}.tsx`。
- **前置依赖**：阶段二完成（实体模型与同步数据结构稳定后再做 SQLite 落库，避免重复迁移表结构）。
- **技术实现思路**：坚持单机单文件 SQLite（零独立数据库容器，依然一条 `docker compose` 启动），数据目录仍只需备份 `./data`！
- **开发难度**：中–高 | **相对工作量**：XL。
- **风险与兼容性**：SQLite 原生模块（若选 `better-sqlite3`）在 Alpine Docker 镜像多架构构建需编译依赖，或优先采用 **Node 22.5+ 内置 `node:sqlite`（零 C++ 编译依赖！）**——这将决定 Dockerfile 基础镜像是否从 `node:20-alpine` 升级至 `node:22-alpine`（需在决策点确认）。
- **测试方案**：旧 JSON -> SQLite 幂等迁移测试、并发写入压测、影记图片鉴权越权测试、观影时长累计准确性单测、手机遥控指令延迟与断线重连测试。
- **验收标准 & 阶段完成标志**：单文件 JSON 体积回落至 <100 KB（仅低频配置），5 个成员各自 500 条记录与 100 张影记截帧下同步延迟 <50ms 且零阻塞主线程；观影统计与实际观看秒数误差 <5%；手机扫码可流畅遥控电脑全屏播放与推片。

---

### 阶段四（v5.1）：务实 AI 能力与外挂字幕深化

- **阶段目标**：把 AI 聚焦到 3 个真正不可替代的高价值场景并管好 Token 成本，同时补全外语片刚需的在线字幕挂载能力。
- **当前存在的问题**：外挂字幕只能本地找好文件再拖进去；AI 缺少追剧前情回顾；`todayTokens` 恒为 0 无法控费；广告上报未真正提取分片 host。
- **计划开发的功能与任务拆解**：
  - `[并行 T4.1]` 在线外挂字幕自动搜索与挂载：服务端新增受控字幕搜索代理（支持免费开源源/用户自配 OpenSubtitles Key），播放页字幕面板一键按片名+集数搜字幕并直接加载，加载后可无缝衔接已修好的 AI 双语翻译与本地缓存。
  - `[并行 T4.2]` AI 追剧前情回顾与多轮模糊寻片：新增 `recap` 场景，续看超过 3 天未看的剧集时提供一键无剧透前情提要（服务端按 `title + episode` 缓存，全家人看同一集只花 1 次 Token）；`⌘K` AI 选片支持 3 轮精炼追问并带“一键入片单/一键搜源”。
  - `[并行 T4.3]` AI 真实 Token 成本账本与限额升级：解析非流式与 SSE 流式（`stream_options: { include_usage: true }`）的真实 `prompt_tokens`/`completion_tokens` 落入 SQLite，后台总览与成员配额支持按调用次数 + Token 上限双维度管控。
  - `[并行 T4.4]` 广告分片 2.0 精准闭环：在 `player-shell` 记录当前播放片段的真实 `frag.url` 与上下文 `#EXT-X-DISCONTINUITY` 信息，用户点击「这段是广告」时自动附带疑似广告域名线索送达 `/admin` 待办队列，管理员一键「核准拉黑」即可全站生效。
- **涉及的现有模块**：`apps/api/src/lib/{ai-relay,ai-prompts}.ts`、`apps/api/src/routes/{ai/*,admin/ai,admin/feedback,ad-blacklist}`、`apps/web/src/components/{command-palette,watch-sidebar/*,player-shell/*}`。
- **前置依赖**：阶段三（SQLite 用于记录 Token 账本与前情缓存）。
- **技术实现思路**：全部严格遵循“无 AI Key 时核心功能零降级、界面干净不报错”。
- **开发难度**：中 | **相对工作量**：M。
- **风险与兼容性**：部分中转站不支持 `include_usage`，需做字符数估算兜底并标注“约计”。
- **测试方案**：SSE usage 解析单测、前情缓存命中测试、字幕代理 SSRF 校验测试、广告分片 host 识别单测。
- **验收标准 & 阶段完成标志**：外语冷门片在播放页 10 秒内可搜挂字幕并稳定完成整集双语翻译不丢行；`/admin` 展示真实 Token 消耗；无 AI 配置时所有非 AI 流程零异常。

---

### 阶段五（v5.2）：私有影视生态整合与大屏适配（可与阶段四并行）

- **阶段目标**：把私有 NAS / Alist / 网盘真正打造成可用的高画质主力片源，并完善客厅大屏与 PWA 体验。
- **当前存在的问题**：WebDAV 仅扫一层且浏览器无法带 Basic Auth 播放；Alist 平铺单文件无剧集分组且外网无法播内网 IP；PWA 无 Service Worker；TV 遥控器在弹窗/播放页体验粗糙。
- **计划开发的功能与任务拆解**：
  - `[串行 T5.1]` 私有源网关与受控媒体流代理：独立 `PRIVATE_MEDIA_ALLOW_LAN` 开关（与 `LIVE_ALLOW_PRIVATE` 解耦）；新增 `/api/private/stream` 鉴权代理接口（支持 HTTP `Range` 字节拖动、透传服务端 Basic Auth/Alist Sign Token、零内存缓冲流式转发），让外网手机安全直播家中 NAS 4K 原盘/MP4/HLS。
  - `[串行 T5.2]` Alist/WebDAV 目录树与剧集聚合 + Emby/Jellyfin 桥接：支持后台按需定时扫描私有源目录建立 SQLite 轻索引（递归目录 + 按文件夹聚合多集剧集），并新增 **Emby / Jellyfin API 只读连接器**（直接复用其现成海报、剧集树与直链/转码流，无需 LibreTV 重复造刮削和转码轮子）。
  - `[并行 T5.3]` 轻量 PWA Service Worker 与 TV 10-foot 模式优化：增加仅缓存 App Shell 与静态资源的轻量 SW（绝不缓存动态视频流，提供更新提示）；优化 TV 端方向键焦点环、弹窗返回键栈管理、以及首页/播放页大屏精简开关。
- **涉及的现有模块**：`apps/api/src/lib/alist-source.ts`、新增 `apps/api/src/lib/media-server-bridge.ts` 与 `/api/private/stream`、`apps/web/src/components/admin/sources/private-sources-section.tsx`、`apps/web/src/lib/tv-focus.ts`。
- **前置依赖**：阶段三（SQLite 私有索引表）。可与阶段四并行推进。
- **技术实现思路**：私有资源优先走「服务端轻量索引 + 受控 Range 代理流 + 现成 Emby/Jellyfin API 桥接」，坚持零重型转码依赖。
- **开发难度**：中–高 | **相对工作量**：L。
- **风险与兼容性**：私有媒体代理直接承载大码率视频下行，必须严格做流背压释放（客户端断开立即 `abort` 上游流防内存/带宽泄漏）并校验用户登录态。
- **测试方案**：Range 请求 `206 Partial Content` 代理单测、客户端断连流清理测试、私有源目录剧集聚合单测、Emby/Jellyfin Mock API 契约测试。
- **验收标准 & 阶段完成标志**：家中 NAS/Alist 多集剧集在站内聚合成单张剧集卡、外网 5G 手机可流畅拖动播放不暴露 NAS 密码；对接现成 Jellyfin/Emby 后 1 分钟内混合检索可播。

---

### 阶段六（v5.5）：长期运维成熟度与质量守卫

- **阶段目标**：把项目从“需要经常照看的自建玩具”打磨为“部署后可安心无人值守运行数年”的成熟产品。
- **当前存在的问题**：无前端组件/E2E 自动化回归测试；无服务端自动定时备份与一键恢复；订阅自动刷新与源站劣化缺乏主动通知管理员机制；跨版本升级缺少数据兼容检查。
- **计划开发的功能与任务拆解**：
  - `[并行 T6.1]` 核心主路径 Playwright E2E 冒烟套件：在 CI 或发版前自动验证 8 条核心路径（登录/注册、首页亮暗主题、聚合搜索、详情弹窗、模拟 HLS 播放与弹幕叠层、片库同步、移动端 390px 顶栏/底栏零溢出、`/admin` 面板加载）。
  - `[并行 T6.2]` 全自动加密备份与一键灾难恢复：支持在 `/admin` 配置定时任务（如每日凌晨 3 点将 SQLite 在线 `.backup` + `libretv-store.json` 打包并本地保留近 7 份 + 可选加密上传至 WebDAV），提供后台「一键导入备份恢复」与跨机迁移向导（明确校验密钥可用性）。
  - `[并行 T6.3]` 无人值守自愈与运维简报：源站订阅按 `refreshDays` 真正由后端定时静默刷新；当全站健康源比例跌破阈值（如 <30%）、磁盘剩余空间告警或备份失败时，主动向管理员发送 Bark/TG 运维提醒；新增后台「网络与系统一键体检」诊断工具。
  - `[并行 T6.4]` 文档总同步与版本迁移规范：彻底同步 `README.md`、`AGENTS.md`、`docs/DEPLOY.md` 与实际代码，固化数据库 Schema 版本号迁移单测（确保任何旧版本 `./data` 升级到最新镜像都能无痛自动升级）。
- **涉及的现有模块**：`apps/api/src/lib/{source-monitor,server-store/*}.ts`、`apps/api/src/routes/admin/system/route.ts`、`apps/web/src/components/admin/system-feedback-panel.tsx`、`.github/workflows/ci.yml`、新增 `e2e/`。
- **前置依赖**：阶段三（SQLite 落位）；其中 `T6.1`（基础 E2E 冒烟）也可提前至阶段二末期启动以保护后续开发。
- **开发难度**：中 | **相对工作量**：M。
- **风险与兼容性**：备份文件必须明确标注加密状态，恢复前自动先备份当前现场防误覆盖。
- **测试方案**：模拟老版本数据升级迁移测试、备份->清空->恢复全链路演练、E2E 连续跑 3 次零抖动。
- **验收标准 & 阶段完成标志**：一条命令可完成从空机恢复全部配置与全家观影记录；PR 合入前自动拦截 UI 叠层/构建/API 回归；连续运行 30 天容器日志与内存曲线平稳。

---

## 14. 各阶段具体任务与验收标准（串并行调度总表）

| 阶段 | 必须串行的主干链 | 可并行推进的任务组 | 核心验收硬指标 |
|---|---|---|---|
| **阶段一（v4.2）** | `T1.1`（同步契约与墓碑）需先定稿 | `T1.2`（真青少年锁/隔离）∥ `T1.3`（代理/字幕/巡检）∥ `T1.4`（收口裸 fetch/小缺陷）∥ `T1.5`（Docker/Nginx/CI） | 4 项基础命令全绿；双端进度同步实测秒级一致；青少年账号抓包无法看 18+ 源；AI 字幕 1000 行零漏翻；容器重启/无 `danmu-api` 时主站照常启动。 |
| **阶段二（v4.3）** | `T2.1`（统一详情）-> `T2.2`（双锚点断源续播） | `T2.3`（真实质量选源）∥ `T2.4`（后台追更推送）∥ `T2.5`（偏好/跳过云同步）∥ `T2.6`（字体子集/死代码清理） | 发现到开播 ≤ 2 步；删源后继续观看 1 键无感迁移；关网页也能收追更推送；首屏字体体积下降 >70%。 |
| **阶段三（v5.0）** | `T3.1`（SQLite 存储与迁移器）必须最先完成 | `T3.2`（真观影统计/家庭片单）∥ `T3.3`（手机遥控大屏）∥ `T3.4`（可选 TMDB 元数据） | `libretv-store.json` 瘦身至 <100KB；旧数据 100% 无损自动迁移；统计时长与实测偏差 <5%；手机扫码可控大屏切集与推片。 |
| **阶段四（v5.1）** | 依赖阶段三 SQLite 账本表 | `T4.1`（在线字幕搜挂）∥ `T4.2`（AI 前情回顾/多轮寻片）∥ `T4.3`（真 Token 账本）∥ `T4.4`（广告 host 精准提取） | 外语片一键搜挂+翻译闭环；后台显示真实 Token；无 AI Key 全站 0 报错。 |
| **阶段五（v5.2）** | `T5.1`（私有 Range 流代理）-> `T5.2`（私有索引 + Emby/Jellyfin 桥接） | `T5.3`（轻量 SW + TV 焦点精修）可与 `T5.1/T5.2` 及阶段四并行 | 外网手机可拖动播放内网 NAS/Alist 多集剧集；Emby/Jellyfin 混合搜播打通；断连上游流即时释放无泄漏。 |
| **阶段六（v5.5）** | 依赖前面各阶段能力定型（`T6.1` 可提前） | `T6.1`（Playwright E2E）∥ `T6.2`（定时加密备份与一键恢复）∥ `T6.3`（无人值守运维告警）∥ `T6.4`（文档总对齐） | 核心 8 条 E2E 冒烟稳定通过；备份恢复演练 0 数据丢失；长期运行磁盘日志增长有硬上限。 |

---

## 15. 功能依赖关系图

```mermaid
flowchart TD
  SyncFix["T1.1 跨端同步闭环与墓碑"] --> PrefSync["T2.5 偏好与共享跳过库云同步"]
  SyncFix --> Sqlite["T3.1 单文件 SQLite 与截图分离"]
  ApiCleanup["T1.4 统一 client-api 收口"] --> DetailHub["T2.1 统一影片详情与真一键秒播"]
  DetailHub --> AutoMigrate["T2.2 双锚点断源无感续播"]
  DetailHub --> Metadata["T3.4 可选 TMDB/豆瓣元数据与真系列串联"]
  ProxyFix["T1.3 代理生效与字幕独立场景"] --> SubSearch["T4.1 在线字幕自动搜挂"]
  ProxyFix --> BgPush["T2.4 服务端定时追更主动推送"]
  AutoMigrate --> BgPush
  Sqlite --> RealStats["T3.2 真实观影统计与年度报告"]
  Sqlite --> TokenLedger["T4.3 真实 AI Token 账本与前情缓存"]
  Sqlite --> PrivateIndex["T5.1-5.2 私有 Range 代理与 NAS/Emby 桥接"]
  Sqlite --> AutoBackup["T6.2 全自动加密备份与一键恢复"]
  RemoteCtrl["T3.3 手机遥控客厅大屏"] --> TvPolish["T5.3 TV 10-foot 焦点精修"]
  OpsHardening["T1.5 容器日志轮转/解耦侧车/CI build"] --> E2E["T6.1 Playwright 核心 E2E 守卫"]
  OpsHardening --> SelfHeal["T6.3 无人值守自愈与运维告警"]
```

---

## 16. 近期最值得执行的十项任务（Top 10）

如果明天就开始动工，按 **投入产出比（ROI）× 根基优先级** 排序，最值得立刻依次交付 Claude Code / DeepSeek 执行的 10 项任务是：

1. **修复播放进度跨设备云同步断链 + `progress` 墓碑与裁剪**（彻底解决“电脑看完手机没记录”和历史删不掉的头号日常痛点）。
2. **补全 `teenMode` 青少年分级锁前后端真拦截 + 修复多账号串户与无痕漏检**（堵住家庭使用场景最尴尬的安全与隐私空洞）。
3. **打通后台 `proxyConfig` 到 `ssrf.ts` + 修复 Telegram 通知走代理 + 取消 `source-monitor` 冻结 `.env`**（让后台运维配置和通知真正名副其实）。
4. **修复 AI 字幕翻译 600 字硬截断 Bug**（新建独立 `subtitle_translate` 场景与动态字符分批，立刻救活外语字幕翻译这一高口碑特性）。
5. **全站统一收口 12+ 处裸 `fetch('/api/...')` + 一揽子高频小缺陷修复**（睡眠定时音量还原、`ai-tab` 防剧透徽章对齐、找回 `volumeBoost` 开关、修正 `manifest.ts` 配色）。
6. **生产容器与 CI 防护加固**（Docker 日志轮转与内存上限、解除 `api` 对 `danmu-api` 的硬启动依赖、修正 Nginx 图片缓存正则与直播超时、CI 加入 Node 20 与 `npm run build`）。
7. **字体子集化转 `.woff2` + 清理 `store.ts` 与过期 Bangumi 死代码/文档**（把首屏字体从 5.61 MB 压到 ~1 MB，同时替后续阶段减轻代码包袱）。
8. **打造统一影片详情抽屉 + 升级首页 Hero 真简介与真「一键秒播」**（用户体感最直观的体验升级，彻底终结“点海报踢回搜索页”的割裂感）。
9. **实现“双锚点”断源无感自动迁移续播 + 站内线路快切**（解决免费采集站频繁挂掉导致追剧断档的行业级痛点）。
10. **合并追更入口并实现服务端定时主动追更推送 + 找回通知配置 UI**（让追更提醒真正能在手机锁屏主动响起，并把个人跳过标记纳入云同步）。

---

## 17. 明确不建议开发的功能

为了守住个人开发者长期可持续维护的底线，以下功能**明确建议拒绝或永久排除**：

1. **任何商业化模块**：会员体系、VIP 权益、积分/签到、支付充值、广告位、引流推广、多租户 SaaS 计费与运营报表（与项目非商业定位根本冲突）。
2. **服务端 FFmpeg 实时视频转码引擎**：极吃 CPU/GPU，普通个人 VPS 根本扛不住，且并发架构复杂；遇到浏览器不支持的 MKV/AC3/DTS 原盘，正确解法是**一键唤起 PotPlayer / IINA / VLC / Infuse** 或桥接已有 Jellyfin/Emby。
3. **自研本地磁盘刮削器与离线 BT/PT 下载器**：不要把 LibreTV 做成“低配版 Jellyfin + qBittorrent + MoviePilot”；这些开源生态已有极其成熟的专业工具，LibreTV 只需做好轻聚合入口与 API 桥接。
4. **TVBOX Spider（`.jar` / `.py` / 加密 JS 站点）执行沙箱**：引入严重 RCE 安全风险与极高的反爬对抗维护黑洞，与 LibreTV 现有的安全不变量背道而驰。
5. **复杂社区社交功能**：用户动态广场、公开评论区、点赞关注私信、内容审核系统——家庭与小圈子有「共享片单 + 轻量一起看 + 求片反馈」已绰绰有余。
6. **微服务拆分 / Redis / Kafka / Elasticsearch / Kubernetes 编排**：单家庭/小范围使用场景并发极低，单进程 Hono + 单文件 SQLite + 内存 LRU + Nginx 反代可轻松支撑数十人同时流畅使用且几乎零运维。
7. **高成本炫技型 AI 功能**：如 AI 生成整片视频解说、AI 自动配音、AI 实时接管首页全部推荐流、通用聊天机器人模式（既贵又慢，且破坏影院专注感）。
8. **过早投入自研多平台原生 App（iOS/Android/Apple TV/HarmonyOS 全套重写）**：在 Web/PWA 底座和 API 契约稳定前维护 4 套客户端代码会直接拖垮个人维护精力；先用 Web + 手机遥控大屏解决 90% 需求，未来保持 API 规范开放供按需轻量套壳即可。

---

## 18. 项目长期维护策略

针对「个人开发者 + AI 编程工具（Antigravity 架构与设计 + Claude Code / DeepSeek 执行）」的长期协作模式：

1. **架构守恒原则（低维护成本第一）**：
   - 坚持 **“单机、少容器、少外部强依赖、单一数据目录 `./data`”**；所有非核心外部服务（`danmu-api`、AI 中转站、TMDB、60s、豆瓣）必须默认可降级，永不阻断启动与核心观影。
2. **数据兼容与备份铁律**：
   - 任何存储 Schema 变更必须配**幂等自动迁移函数 + 老数据迁移单元测试**；
   - 建立「版本升级前自动备份 `./data`」习惯，并在 `deploy/remote-up.sh` 中增加升级前轻量快照。
3. **面向 AI 协作的代码健康红线**：
   - 控制单文件体积（尽量 <500 行），持续拆分超长页面（如 `watch/page.tsx`、`shorts/page.tsx`、`store.ts`），否则 AI 改代码极易产生上下文盲区；
   - 坚持“单测 + E2E 冒烟 + `build`”三层 CI 守卫，把每次修过的坑变成永久自动化回归用例；
   - 每个大版本收尾强制做一次 **“文档与死代码清扫”**（同步 `README.md` / `AGENTS.md` / `DESIGN.md`，删掉废弃路由与垫片），防止文档误导下一轮 AI 开发。
4. **按“季度小步快跑”而非“一年重构一次”节奏演进**：
   - 每次给 Claude Code 下发聚焦在 1–3 个关联模块的小批次施工提示词，验收通过立即合并，保持 `main` 分支随时可部署。

---

## 19. 已拍板定案的十二项关键决策（架构师定版）

### 19.1 战略与产品方向决策（6 项）

以下 **6 个关键产品与技术决策已由架构师正式拍板定案**（详见 `v4.2-stage1-claudecode-prompts.md` 施工总册）：

1. **发展路线确认**：你是否认可推荐的 **「B+ 稳健融合路线」**（先 1–2 个版本彻底修完断链与核心体验 -> 升 SQLite 底座 -> 做私人影院中心 + 手机遥控 + 精选 3 项 AI + NAS/Emby 桥接），还是更倾向更克制的 **纯路线 A（精致轻量）**？
2. **Node 生产运行时与 SQLite 方案**：阶段三迁移高频数据到单文件 SQLite 时，是否接受将 Docker 生产基础镜像从 `node:20-alpine` 升级为 **`node:22-alpine`**，从而直接使用 Node 内置 `node:sqlite`（零原生 C++ 编译依赖、多架构构建极快、且与你当前 CI 的 Node 22/24/26 完全对齐）？
3. **动漫中心与 Bangumi 的最终去留**：代码中已经下线了 Bangumi 放送表、改成了采集站动漫目录直聚。你是决定**彻底清理残留的 `bangumi` 路由与相关文档**，还是希望未来在 `/weekly` 或 `/anime` 中**重新以可选副模式保留新番放送日历**？
4. **私有资源整合深度**：你日常实际使用的私有片库是什么形态？是 **Alist / 夸克阿里云盘挂载**、**纯 WebDAV（群晖/极空间/飞牛 NAS）**，还是已经部署了 **Emby / Jellyfin / Plex**？这决定阶段五优先打磨哪一条连接器。
5. **可选 TMDB 元数据 Key 策略**：为了补全高清 16:9 剧照、真实演职员表与真正的“系列宇宙串联”，是否认可我们在后台提供「**可选填个人免费 TMDB API Key（不填则自动降级豆瓣+采集站）**」的设计？
6. **低频模块投入边界**：对于「短剧专场 `/shorts`」「IPTV 多屏直播 `/live`」「轻量一起看」，是否同意进入 **“只修 Bug、不再大幅投入新特性”** 的维护态，把主要精力集中在「发现/详情/播放/片库/同步/家庭/NAS」主干上？

### 19.2 既有门禁保留项专项处置方案（6 项）

针对前期重构刻意保留的 6 个「待人工决策项」，逐一核查最新源码后的处置方案、风险与执行排期如下：

| 编号 | 议题 | 源码核查结论（已验证事实） | 推荐处置方案 | 风险与兼容护栏 | 建议纳入批次 |
|---|---|---|---|---|---|
| **L-02** | `/api/status` 未登录态契约 | [`status/route.ts:28-83`](file:///D:/text1/agy/LibreTV/apps/api/src/routes/status/route.ts#L28-L83) 在未登录时直接下发全部 `defaultSources` / `defaultLiveSources` / `defaultSubscriptions` 真实 URL、`privateSources` 列表与 `adBlacklist`；登录页与匿名态**并不需要**任何源 URL（[`providers.tsx:44-49`](file:///D:/text1/agy/LibreTV/apps/web/src/components/providers.tsx#L44-L49) 首屏未登录跑 `applyEnvPresets` 甚至会对预置订阅白打 401）。 | **按登录态裁剪**：`!verified` 时只下发登录与站点外壳所需公开字段，源列表/黑名单一律置空；登录/注册成功后强制先 `fetchQuery(STATUS_QUERY_KEY, { staleTime: 0 })` 再调 `applyEnvPresets(freshStatus, { verified: true })`。阶段二再进一步把已登录态也收口为纯 `sourceKey` 彻底隐藏源 URL。 | 必须在登录弹窗、`/login`、`/register` 三条入口统一验证登录后立即拉到完整源，防止复现 `subscription-sync.ts:206` 提到的“拿旧缓存 status”陷阱；同步更新 `status/route.test.ts`。 | **阶段一（T1.6）** |
| **U-07** | 未在前端调用的 3 个后端路由 | ① `/api/source/test` 仅 `guardRequest`（普通成员可传任意 URL 探测，且后台已有更安全的 `admin/sources`）；② `/api/publish` 仅 `guardRequest` 且向第三方匿名粘贴板外发源列表；③ `/api/bangumi/calendar` 已被首页/周更/动漫全线下线。前端 `client-api.ts:388,406` 残留方法全站零调用。 | **分类清理**：**直接删除** `/api/source/test` 与 `/api/publish`（收窄攻击面、杜绝第三方外发）；`/api/bangumi/calendar` 与决策点 19.1 #3 联动，**默认建议同步删除**（连同 `lib/bangumi.ts` 及过期文档）；同步清理 `registry.generated.ts` 与 `client-api.ts`。 | 若你有个人外部脚本在调 `/api/publish` 或 `/api/bangumi/calendar`，可单独保留对应只读路由；否则整洁删除零负担。 | **阶段一（T1.6）** |
| **U-06** | `store.ts` 历史 v3 持久化字段 | [`store.ts:1080-1109`](file:///D:/text1/agy/LibreTV/apps/web/src/lib/store.ts#L1080-L1109) 仍在持久化 `customAPIs`、`subscriptions`、`liveSubscriptions`、`envSubsSeen`、`doubanCategories`，文件内堆积数百行已废弃的客户端加源 CRUD，总长 1,231 行。 | **版本升 `v11` + `migrate()` 无损清洗**：保留 `persist` 版本号演进机制，在 `migrate` 中针对 `< 11` 快照静默删除废弃 v3 键、100% 保留 `selectedKeys`/`skipMarks`/`danmakuSettings`/`playerCustomSettings` 等个人偏好；从运行时状态与 `partialize` 移除死字段和死 CRUD Actions。 | 需先确认你是否依赖后台 `legacyAllowClientSources` 兼容开关（默认关闭）；补齐真实 v3/v9/v10 老 `localStorage` 快照升级单测确保零报错。 | **阶段二（T2.6）** |
| **A-04** | 根 `package.json` 运行时依赖下沉 | 根 [`package.json:21-38`](file:///D:/text1/agy/LibreTV/package.json#L21-L38) 混装前后端全部依赖；`apps/api/package.json` 零声明；[`Dockerfile.api:38-40`](file:///D:/text1/agy/LibreTV/deploy/Dockerfile.api#L38-L40) 依赖 npm hoisting 直接拷贝 `/app/node_modules/{hono,@hono,undici}` 且构建时白装整套 Next/React。 | **独立小批次下沉 + Docker 实测门禁**：后端 3 项迁入 `apps/api/package.json`，前端 13 项迁入 `apps/web/package.json`，根仅留公共 `devDependencies`；同步改造 `Dockerfile.api` 按工作区安装并校验外部包路径，本地/CI 实测构建 `api` & `web` 双镜像并验证 `/api/health` 与 SSR 200 后才合并。 | 严禁不跑 Docker 实测只改 `package.json`；务必锁清 `package-lock.json` 并确认 Next.js `outputFileTracingRoot` 在 standalone 输出中完整收集全部依赖。 | **阶段一收尾（T1.7，独立 PR）** |
| **U-04** | `page-transition.tsx` 与 `spring-drawer.tsx` | 均全仓零引用；全站实际抽屉 [`drawer.tsx`](file:///D:/text1/agy/LibreTV/apps/web/src/components/drawer.tsx)（280 行）已具备 CSS 滑入、焦点陷阱、非模态模式与移动端跟手下拉把手，能力远强于 `spring-drawer.tsx`；`page-transition.tsx` 在 App Router 中易干扰 `sticky` 导航。 | **直接删除两文件及 `motion/index.ts` 导出**，继续保留实际在用的 `MotionCard` / `SlidingTabs` / `SkeletonShimmer` / `SpringDialog`。 | 零运行风险；后续如统一详情抽屉需弹簧动效，直接增强 `drawer.tsx`，不维护双套抽屉组件。 | **阶段一（T1.6）** |
| **测试提速** | `search/route.test.ts` 28 次真实 DNS 解析 | [`search/route.test.ts:387-468`](file:///D:/text1/agy/LibreTV/apps/api/src/routes/search/route.test.ts#L387-L468) 虽 mock 了 `fetch`，但 `checkUpstreamAllowed` 仍对不存在的 `ai-a..d.example.com` 发起真实系统 `dns.lookup`（NXDOMAIN 不写缓存，28 次重复耗时 ~12s）。 | **补 `node:dns/promises` mock**：在 `search/route.test.ts` 顶部 mock `dns.lookup` 返回固定公网测试 IP（`93.184.216.34`），`beforeEach` 调 `clearDnsCache()`，将用例耗时压至 <100ms 且支持完全离线稳定运行。 | 不影响任何 SSRF 测试真实性（SSRF 逻辑由独立 `ssrf.test.ts` 专项验证）。 | **阶段一（T1.6）** |

---

## 20. 最终总结与开发建议

最后，直面回答你提出的七个核心问题：

- **我的项目现在处于什么阶段？**  
  处于 **“骨架先进、功能面很广、视觉已成型，但正处于从『功能拼装期』跨越到『日常可靠闭环期』的关键拐点”**（v4.1 架构收口刚完成，基础已经打得很好）。
- **目前真正缺少什么？**  
  不是缺更多新页面或新按钮，而是缺 **“全链路可靠性与数据主权闭环”**——具体就是：可靠的跨设备同步、真正生效的家庭青少年锁与后台代理、不会因为采集站跑路就作废的双锚点片库与断源续播、扛得住多年积累的 SQLite 底座，以及防回归的前端自动化验证。
- **接下来应该优先做什么？**  
  严格先执行 **阶段一（v4.2 止血硬化）** 和 **阶段二（v4.3 核心观影体验跃升）**，即第 16 节列出的 Top 10 任务。
- **为什么要按照这个顺序开发？**  
  因为只有先把“同步失灵、字幕截断、容器日志风险、断源死胡同、浏览割裂”这些每天都会踩到的坑填平，再升级 SQLite 底座，后续做个人影院统计、家庭共享、NAS 融合与务实 AI 才不会建立在沙子上，也能避免表结构反复推倒迁移。
- **哪些功能值得长期投入？**  
  ① 极速且能自动断源自愈的**播放与选源引擎**；② 脱离单一源站束缚、可伴随多年的**个人片库/高光影记/观影档案**；③ **统一详情 + 手机遥控大屏 + 服务端主动追更**；④ **私有 NAS / Alist / Emby 混合无缝接入**；⑤ 保持克制的 **v5 画廊视觉与低运维自托管体验**。
- **哪些事情现在完全没有必要做？**  
  服务端转码、自研本地磁盘刮削器、BT/PT 下载集成、TVBOX Spider 沙箱、花哨的社交广场、微服务/重型中间件、以及过早重写多端原生 App。
- **这个项目未来最终能够达到什么样的高度？**  
  坚持非商业化与克制迭代，LibreTV 完全可以成长为一套 **“视觉媲美 Apple TV、播感贴近 Infuse、私人片库有 Letterboxd 的温度、同时兼顾全网聚合与家庭私有 NAS、一台小服务器能安稳陪伴家人看片五年”** 的标杆级个人开源影院作品。

> **当前状态**：全部 12 项关键决策（6 项战略方向 + 6 项门禁保留项）已正式拍板定案；阶段一（v4.2 止血硬化与门禁项收口）的 4 批次 Claude Code（DeepSeek）可执行施工提示词总册已生成。
