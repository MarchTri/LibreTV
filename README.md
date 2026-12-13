<div align="center">

---

## 项目定位

<table>
<tr>
<td width="33%" valign="top">

---

## 界面预览

<table align="center">
<tr>
<td align="center" width="50%"><b>发现首页与聚合搜索</b><br><img src="docs/function/12-v4-home-announcement-search-categories.png" alt="发现首页与搜索" width="100%"></td>
<td align="center" width="50%"><b>播放器与弹幕工作台</b><br><img src="docs/function/13-v4-custom-player-danmaku-studio.png" alt="播放器与弹幕设置" width="100%"></td>
</tr>
<tr>
<td align="center"><b>动漫与追更日历</b><br><img src="docs/function/17-v4.1-anime-bangumi-and-weekly-hub.png" alt="动漫与周更" width="100%"></td>
<td align="center"><b>后台源治理与 AI 中转</b><br><img src="docs/function/14-v4-admin-ai-source-governance.png" alt="管理后台" width="100%"></td>
</tr>
</table>

<details>
<summary>更多界面截图</summary>

<br>

<table align="center">
<tr>
<td align="center" width="50%"><b>短剧竖屏舞台</b><br><img src="docs/function/02-short-drama.png" alt="短剧" width="100%"></td>
<td align="center" width="50%"><b>多端响应式</b><br><img src="docs/function/06-multi-device-responsive.png" alt="多端适配" width="100%"></td>
</tr>
<tr>
<td align="center"><b>片库与命令板</b><br><img src="docs/function/07-library-and-cmdk-ai.png" alt="片库" width="100%"></td>
<td align="center"><b>超级岛与通知</b><br><img src="docs/function/09-hyperos4-super-island.png" alt="超级岛" width="100%"></td>
</tr>
</table>

完整设计稿索引见 [docs/function/README.md](./docs/function/README.md)。

</details>

---

## 核心能力

### 发现与检索

- **多源聚合搜索**：服务端并行抓取多个采集站，NDJSON 流式逐源返回；同名影片按标题归一化合并为一张卡片，展开即可对比来源与画质，单源失败不影响整体结果。
- **搜索 2.0**：标注真实分辨率与编码（4K / 1080P / 720P、HEVC / H.264），支持画质 / 速度 / 更新排序、繁简与错字容错、私有 NAS / Alist 源优先与智能并行选源秒播。
- **首页推荐**：豆瓣分类、Bangumi 新番放送表、影视热榜（60s API）三选一，服务端直连加缓存，免 key 免配置。
- **分类发现 `/discover`**：频道、地区、题材、排序组合筛选，URL 参数持久化，结合本地历史与 AI 口味关键词重排，支持不感兴趣负反馈。
- **追更与动漫**：`/weekly` 按北京时间聚合 Bangumi 与采集站近 7 天更新；`/anime` 提供当季放送日历与豆瓣动漫双模式。
- **短剧 `/shorts`**：9:16 竖屏沉浸舞台，题材筛选、选集、自动连播、上下滑切集，支持弹幕与进度保存。
- **命令板**：`⌘K` / `Ctrl+K` 唤起，本地历史与片库秒搜、在线多源直搜、AI 自然语言选片和快捷命令。

### 播放体验

- **播放内核**：ArtPlayer 5 + hls.js + mpegts.js，支持 HLS / HTTP-FLV / MP4；切集与换源复用播放器实例并保留播放秒数，弱网降级、断流热换源。
- **跨源弹幕**：聚合 `danmu.zxz.ee` 公共库、dandan-compat 兼容接口、直连模板与 B 站 XML，按片名与集数匹配去重；支持手动纠偏、发送、透明度 / 字号 / 速度 / 显示区域 / 屏蔽词调节与进度条高能曲线。Compose 内置 `danmu-api` 侧车，一键启动即可命中主流平台全网弹幕。
- **多语言字幕**：外挂 `.srt` / `.vtt` / `.ass` 拖放加载，自动识别编码；中英 / 中日双语切换、时间轴微调、样式定制与 AI 实时翻译。
- **智能跳过**：片头 / 中段 / 片尾任意区间标记，同剧自动复用；自动跳过带撤销提示，命中区间在进度条着色，侧栏非模态可边看边标。
- **手势与倍速**：0.5x 到 3.0x 档位，桌面长按 `→` 或移动端长按画面临时 3 倍速；移动端左亮右音、防误触锁屏，TV 遥控器方向键焦点导航。
- **观影周边**：唤起 PotPlayer / IINA / VLC / Infuse、批量下载、带字幕截图、AB 区间循环、深夜人声增强、纯音频听剧与睡眠定时；按 `B` 保存时间点、截帧、当下字幕与随感为高光影记。
- **AI 伴看与防剧透**：播放页助手按已看进度锁定回答，未看集数的简介与缩略图默认模糊。

### 个人影院与社交

- **我的片库 `/library`**：在看 / 想看 / 已看 / 自定义片单 / 影记五态管理，月度观影统计，追剧静默检查新集数并展示更新角标。
- **追更通知**：后端支持 Telegram / Bark / 企业微信三渠道，片库页会在检测到更新时触发推送（配置项保存在本地设置，当前未提供独立配置面板）。
- **片单分享 `/share/[token]`**：生成只读链接，支持密码解锁后跳转播放。
- **一起看**：播放页创建或加入房间，SSE 同步播放状态与极简聊天。
- **跨屏接力与投屏**：扫码在其他设备续播；投屏走浏览器 Remote Playback / AirPlay，依赖浏览器与设备支持。
- **多端漫游**：历史和进度按 `profileId` 隔离存于 IndexedDB，登录后经 `/api/sync/*` 与服务端同步；WebDAV（坚果云 / Alist / NAS）作为外部备份，另有无痕观影模式。

### 直播与平台

- **直播**：M3U 多源聚合、频道分组筛选与搜索、URL 深链与键盘换台；HLS 与 HTTP-FLV 双协议，直连失败自动走代理与备用源；XMLTV 节目单与预约提醒、频道收藏与 M3U 导出；1 / 2 / 4 路分屏同看。项目不内置频道源，仅解析与播放第三方公开列表。
- **管理后台 `/admin`**：仅管理员可访问，复用同一套视觉语言，模块覆盖总览、影视与直播源、AI 中转站、弹幕与净化、网站管理、用户与注册、待办与运维，支持 `?tab=sources` 深链直达。
- **AI 中转站池**：集中管理多个 Chat Completions 兼容中转站，API Key 仅加密存服务端，表单只显示掩码并支持一键测活；SSE 流式代理、故障转移与成员每日限额。
- **登录与多账号**：默认单密码模式，可切换多账号；注册支持开放 / 邀请码 / 审批三种模式（默认关闭），成员数据隔离，设备会话可查看与踢下线。
- **超级岛与 PWA**：应用内顶部弹性超级岛胶囊联动下载、AI 思考、切源测速与追更提示，通过 Media Session API 对接系统媒体控制，原生焦点通知桥接为预留协议；提供 Web App Manifest 与图标，可添加到主屏幕（不含 Service Worker 离线缓存）。

---

## 页面与接口

| 路由                       | 说明                                                          |
| -------------------------- | ------------------------------------------------------------- |
| `/`                      | 发现首页：Hero、继续观看、推荐榜单；`/?s=关键词` 为聚合搜索 |
| `/discover`              | 多维分类发现                                                  |
| `/weekly`                | 本周更新追更日历                                              |
| `/anime`                 | 动漫专场                                                      |
| `/shorts`                | 短剧专场                                                      |
| `/library`               | 我的片库与观影统计                                            |
| `/live`                  | IPTV 直播与多画面同屏                                         |
| `/watch`                 | 播放页：选集、换源、弹幕、字幕、跳过、AI 伴看、一起看         |
| `/share/[token]`         | 片单只读分享页                                                |
| `/login` / `/register` | 登录与注册                                                    |
| `/admin`                 | 管理后台                                                      |
| `/about`                 | 关于、快捷键与免责声明                                        |

后端共注册 50 余条路由，均在 `apps/api/src/routes` 下，注册表为 `registry.generated.ts`。

| 分组       | 路径                                                                                                            | 说明                                                                         |
| ---------- | --------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| 基础       | `/api/health`、`/api/status`                                                                                | 健康检查；站点状态、只读源视图、公告与注册策略                               |
| 鉴权       | `/api/auth`、`/api/auth/register`、`/api/auth/sessions`                                                   | 登录登出、注册、设备会话管理                                                 |
| 检索与详情 | `/api/search`、`/api/detail`、`/api/quality`、`/api/source/test`                                        | 聚合搜索（`?stream=1` 为 NDJSON）、详情、画质探测、源测活                  |
| 推荐       | `/api/douban`、`/api/anime`、`/api/bangumi/calendar`、`/api/hot-list`、`/api/weekly`                  | 豆瓣、动漫、放送表、热榜、追更日历                                           |
| 代理       | `/api/proxy`、`/api/proxy/:url`                                                                             | 图片与媒体代理，带 SSRF 校验与 Nginx 边缘缓存                                |
| 弹幕       | `/api/danmaku`、`/api/danmaku/send`                                                                         | 跨源聚合与发送                                                               |
| 直播       | `/api/live/playlist`、`/api/live/epg`、`/api/live/probe`、`/api/live/stream`、`/api/live/stream/:url` | M3U 解析、EPG、测活与长连接转发                                              |
| AI         | `/api/ai/chat`、`/api/ai/models`、`/api/ai/test`                                                          | SSE 流式对话、模型列表、连通测试                                             |
| 个人数据   | `/api/sync`、`/api/sync/webdav`                                                                             | 服务端同步与 WebDAV 备份                                                     |
| 社交       | `/api/party`、`/api/party/:roomId/*`、`/api/share`、`/api/share/:token`                                 | 一起看房间与片单分享                                                         |
| 其他       | `/api/feedback`、`/api/notify`、`/api/source-list`、`/api/publish`、`/api/ad-blacklist`               | 反馈、推送、订阅解析、源发布、广告域名黑名单                                 |
| 后台       | `/api/admin/*`                                                                                                | 总览、源、AI、弹幕、站点、成员、注册、公告、系统与反馈；全部经管理员角色校验 |

---

## 技术架构

```mermaid
flowchart LR
    U[浏览器] --> N[Nginx 对外 8080]
    N -->|页面| W[Web :3000<br/>Next.js Standalone]
    N -->|/api/*| A[API :8081<br/>Hono 单文件]
    A --> D[(data/libretv-store.json<br/>AES-256-GCM)]
    A --> S[采集站 / 豆瓣 / Bangumi / 60s]
    A --> M[danmu-api 侧车 :9321]
    A --> AI[AI 中转站池]
```

```text
LibreTV/
├─ apps/
│  ├─ web/                 纯前端：Next.js 15 + React 19 + TypeScript strict，零 API 路由
│  └─ api/                 独立后端：Node.js 20 + Hono + undici，打包为单文件 dist/index.mjs
├─ packages/shared/        前后端共享 DTO 与纯算法：分类归一化、标题归一化、剧集对齐、
│                          弹幕与字幕解析、M3U / TVBOX / 订阅解析、周更计算等
├─ deploy/                 Dockerfile.web / Dockerfile.api / nginx.conf / 部署脚本
├─ docs/                   视觉规范、功能设计稿、部署指南与采集源实测交付物
├─ tests/                  仓库级守卫测试（零 Emoji、订阅交付物校验）
└─ docker-compose.yml      四容器编排
```

| 层   | 选择                                                                                                                         |
| ---- | ---------------------------------------------------------------------------------------------------------------------------- |
| 前端 | Next.js 15 App Router、React 19、TypeScript strict、Tailwind CSS 语义 token、framer-motion、zustand + dexie + TanStack Query |
| 播放 | ArtPlayer 5、hls.js、mpegts.js、mux.js                                                                                       |
| 后端 | Node.js 20、Hono、@hono/node-server、undici（SSRF 校验、出网代理、连接池）                                                   |
| 存储 | 个人数据 IndexedDB；服务端配置 AES-256-GCM 加密原子写入 `data/libretv-store.json`                                          |
| 视觉 | [DESIGN.md](./DESIGN.md)：珍珠白画廊与哑光暗色双主题、全端悬浮玻璃导航、自定义字体                                            |

生产环境为四个容器，`Nginx` 是唯一对外入口：

| 容器          | 职责                                                                                   | 端口                        |
| ------------- | -------------------------------------------------------------------------------------- | --------------------------- |
| `nginx`     | 同域反代：`/api/*` 到后端，其余到前端；SSE / NDJSON / 直播流零缓冲，图片代理边缘缓存 | 对外 `${HOST_PORT:-8080}` |
| `web`       | Next.js 15 Standalone 纯前端                                                           | 容器内 3000                 |
| `api`       | Hono 后端：聚合搜索、代理、鉴权、AI、弹幕、直播转发、加密持久化                        | 容器内 8081                 |
| `danmu-api` | 全网弹幕聚合侧车，暴露 dandan-compat 接口供 `api` 内网直连                           | 仅容器内 9321，不映射宿主机 |

开发时前端通过 `next.config.ts` 的 rewrites 把 `/api/*` 转发到 `API_INTERNAL_URL`，生产环境由 Nginx 完成同样的事。服务端配置的唯一真相源是 `data/libretv-store.json`；尚未初始化后台配置时平滑回落到 `.env`。

---

## 快速开始

### 环境要求

- Node.js 20 及以上，随附的 npm
- Docker 24+ 与 Compose v2（容器部署时）

### Docker Compose（推荐）

```bash
cp .env.example .env
# 至少修改 PASSWORD，建议显式生成 PROXY_SECRET：openssl rand -hex 32

mkdir -p data && chown -R 1001:1001 data   # Linux 宿主机：容器内为非 root 用户
docker compose up -d --build
docker compose ps
curl -fsS http://127.0.0.1:8080/api/health
```

- Compose 默认由源码构建前端与后端；同时声明了 GHCR 镜像名，可用 `LIBRETV_API_IMAGE` / `LIBRETV_WEB_IMAGE` 覆盖为预构建镜像。
- 对外端口由 `HOST_PORT` 控制，访问 `http://服务器IP:8080`。
- `./data` 必须持久化挂载，全部服务端配置都加密保存在其中。
- `NPM_REGISTRY` 可切换构建阶段的 npm 镜像源，默认使用 npmmirror。

### 本地开发

```bash
npm install

# Windows PowerShell
$env:PASSWORD = "your-password"
# macOS / Linux
export PASSWORD=your-password

npm run dev
```

前端在 http://localhost:3000 ，后端在 http://localhost:8081 （健康检查 `/api/health`）。根目录 `.env` 供 Compose 读取，开发脚本不会自动加载它，请在 shell 中直接导出环境变量。

| 命令                  | 说明                                                             |
| --------------------- | ---------------------------------------------------------------- |
| `npm run dev`       | 并行启动后端（8081）与前端（3000）                               |
| `npm run typecheck` | 全工作区 TypeScript 类型检查                                     |
| `npm run lint`      | ESLint 检查三个工作区与仓库守卫测试                              |
| `npm test`          | 四个 Vitest 工程全量单测                                         |
| `npm run build`     | 依次构建 shared、api、web                                        |
| `npm start`         | 启动编译后的独立后端；前端另用 `npm run start -w @libretv/web` |

### Windows 一键部署

目标服务器已配置 SSH 公钥登录时：

```powershell
.\deploy\upload-deploy.ps1 -ServerHost <服务器IP> -ServerUser root -RemoteDir /opt/libretv
```

脚本排除 `node_modules`、`.next`、`dist`、`.git`、`.env`、`data` 后打包上传，并在远端执行 `deploy/remote-up.sh` 完成构建、启动与健康检查；不会覆盖服务器上已有的 `.env` 与 `data/`。

### 不用 Docker 直接运行

```bash
npm ci
npm run build

PASSWORD=your-password node apps/api/dist/index.mjs     # 后端 :8081
PASSWORD=your-password npm run start -w @libretv/web   # 前端 :3000
```

两个进程都要启动。对外建议仍用 Nginx 同域反代（参考 `deploy/nginx.conf`），否则需要配置 `CORS_ORIGINS` 或 `NEXT_PUBLIC_API_BASE`。

### HTTPS、备份与升级

公网部署建议套 HTTPS：登录密码在 POST body 中明文传输。保持 `HOST_PORT=8080`，用宿主机 Nginx / 宝塔 / 1Panel 反代到 `127.0.0.1:8080`，或用 Caddy / Traefik 终结 TLS；配置后设 `COOKIE_SECURE=true` 并重启 api。会话 cookie 的 `Secure` 标记默认按 `x-forwarded-proto` 推导，因此 HTTP 直连也能登录。

备份 `data/` 与 `.env` 即可。`PROXY_SECRET` 与 `PASSWORD` 参与派生加密密钥，迁移服务器时两者必须与 `data/` 一起迁移，否则旧数据无法解密。升级执行 `git pull && docker compose up -d --build`，用 `/api/status` 的 `version` 字段核对结果。

---

<details>
<summary><b>配置参考（点击展开）</b></summary>

后台 `/admin` 的配置永远优先；下表变量仅在尚未初始化对应后台配置时生效。下表为代码内默认值，`.env.example` 中的示例值可按需要调整，二者不一致时以代码为准。

**端口与构建**

| 变量                                          | 默认                                            | 说明                                                                |
| --------------------------------------------- | ----------------------------------------------- | ------------------------------------------------------------------- |
| `HOST_PORT`                                 | `8080`                                        | Nginx 对外端口                                                      |
| `NPM_REGISTRY`                              | `https://registry.npmmirror.com`              | 构建阶段 npm 镜像源                                                 |
| `API_PORT` / `API_HOST`                   | `8081` / `0.0.0.0`                          | 后端监听地址                                                        |
| `LIBRETV_DATA_DIR`                          | `./data`（容器内 `/app/data`）              | 加密 store 目录，务必挂载持久化卷                                   |
| `API_INTERNAL_URL`                          | `http://127.0.0.1:8081`                       | Next 服务端转发 `/api/*` 的目标，容器内自动为 `http://api:8081` |
| `NEXT_PUBLIC_API_BASE`                      | 空                                              | 前后端分域部署时的外部 API 根地址，同域反代留空                     |
| `CORS_ORIGINS`                              | `http://localhost:3000,http://127.0.0.1:3000` | 允许跨域的前端 Origin，逗号分隔                                     |
| `LIBRETV_API_IMAGE` / `LIBRETV_WEB_IMAGE` | `ghcr.io/librespark/libretv-{api,web}:latest` | Compose 使用的镜像名，配合构建或改用预构建镜像                      |
| `DANMU_API_IMAGE`                           | `logvar/danmu_api:latest`                     | 弹幕聚合侧车镜像                                                    |

**鉴权与安全**

| 变量              | 必填 | 说明                                                                           |
| ----------------- | ---- | ------------------------------------------------------------------------------ |
| `PASSWORD`      | 是   | 站点访问密码，单密码模式下登录即为管理员                                       |
| `PROXY_SECRET`  | 否   | 会话与代理签名密钥，不设置时从 `PASSWORD` 派生；多实例与跨机迁移务必显式设置 |
| `COOKIE_SECURE` | 否   | 覆盖会话 cookie 的 `Secure` 标记，默认按 `x-forwarded-proto` 推导          |

**上游抓取、代理与直播**

| 变量                                  | 默认                            | 说明                                                                                          |
| ------------------------------------- | ------------------------------- | --------------------------------------------------------------------------------------------- |
| `REQUEST_TIMEOUT` / `MAX_RETRIES` | `8000` / `1`                | 上游请求超时（毫秒）与重试次数                                                                |
| `SEARCH_MAX_PAGES`                  | `3`                           | 单源最多抓取页数（1–50），实际页数与源站 `pagecount` 取较小值                              |
| `SEARCH_SOURCE_TIMEOUT_MS`          | `10000`                       | 单源搜索总死线（3000–60000 毫秒），同时作为健康熔断判定依据                                  |
| `USER_AGENT`                        | Chrome UA                       | 代理请求 UA                                                                                   |
| `FALLBACK_CORS_PROXY`               | 空                              | 豆瓣 / Bangumi 直连被拒时的降级 CORS 代理                                                     |
| `60S_API_BASE`                      | `https://60s.crystelf.top`    | 热榜推荐源实例，失败自动回退官方公共实例                                                      |
| `BANGUMI_API_BASE`                  | `https://api.bgm.tv/calendar` | Bangumi 放送表镜像或反代地址                                                                  |
| `HTTPS_PROXY` / `HTTP_PROXY`      | 空                              | 出网代理。Node 不继承系统代理，必须显式配置；走代理时连接层 SSRF 校验不再生效，请只配可信代理 |
| `NO_PROXY`                          | 空                              | 代理例外列表，建议加入视频 CDN 域名避免播放流量绕行                                           |
| `LIVE_ALLOW_PRIVATE`                | `0`                           | 设为 `1` 时仅对直播流放行内网与保留地址                                                     |
| `DANMAKU_INTERNAL_URL`              | `http://danmu-api:9321`       | api 容器内访问弹幕侧车的地址，后台自建兼容源留空时自动回落                                    |
| `DEFAULT_DANMAKU_API_URL`           | 空                              | 外部自建 danmu_api 地址，优先级高于内置侧车                                                   |

**首次初始化默认值**

| 变量                         | 说明                                                                                                                                         |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `DEFAULT_SOURCES`          | 预置采集站 JSON 数组：`[{"name":"示例源","url":"https://example.com/api.php/provide/vod","detail":"https://example.com","isAdult":false}]` |
| `DEFAULT_LIVE_SOURCES`     | 预置直播源 JSON 数组：`[{"name":"源名","url":"https://.../list.m3u","epg":"https://.../epg.xml.gz"}]`                                      |
| `DEFAULT_SUBSCRIPTIONS`    | 预置订阅 JSON 数组，字符串或 `{url,name,refreshDays}` 对象；`refreshDays` 夹在 1–365。刻意不内置任何默认订阅                            |
| `DEFAULT_RECOMMEND_SOURCE` | 首页推荐源：`douban` / `bangumi` / `hot-list`，默认 `hot-list`；仅对未主动选择过的用户生效                                           |
| `DEFAULT_IMAGE_MODE`       | 封面加载模式：`direct`（原站直连优先）/ `proxy`（内置代理优先），默认 `direct`                                                         |

</details>

---

<details>
<summary><b>数据源订阅格式（点击展开）</b></summary>

订阅由服务端拉取并经过 SSRF 校验，托管地址无需配置 CORS。按内容结构自动识别以下三种格式。

**LibreTV-SourceList JSON**

```json
{
  "name": "我的源列表",
  "version": 2,
  "sources": [
    {
      "name": "示例点播源",
      "url": "https://example.com/api.php/provide/vod",
      "detail": "https://example.com",
      "isAdult": false
    }
  ],
  "liveSources": [
    {
      "name": "示例直播源",
      "url": "https://example.com/list.m3u",
      "epg": "https://example.com/epg.xml.gz"
    }
  ]
}
```

| 字段                   | 必填 | 说明                                                     |
| ---------------------- | ---- | -------------------------------------------------------- |
| `name` / `version` | 否   | 列表名称与格式版本，当前为 `2`                         |
| `sources`            | 否   | 点播源数组，最多 100 个，超出截断                        |
| `sources[].url`      | 是   | 采集接口地址，必须公网 http(s)，结尾 `/` 自动去除      |
| `sources[].detail`   | 否   | 详情页根地址，接口拿不到播放地址时用于提取               |
| `sources[].isAdult`  | 否   | 成人标记，默认 `false`；标记后显示徽章并被成人过滤拦截 |
| `liveSources`        | 否   | 直播源数组，最多 50 个                                   |
| `liveSources[].url`  | 是   | M3U 播放列表地址                                         |
| `liveSources[].epg`  | 否   | XMLTV 节目单地址，支持 `xml` 与 `xml.gz`             |

裸数组 `[{"name":"...","url":"..."}]` 视为点播源；只有 `sources` 或只有 `liveSources` 的订阅照常可用，两者都缺时提示格式不正确。

**兼容 TVBOX 配置**

订阅地址可直接填 `{"sites":[...],"lives":[...]}` 形式的 TVBOX 配置：

- 点播导入 `sites` 中 `type: 1` 的 JSON 接口；省略 `type` 或写 `0` 但地址命中 `api.php/provide/vod` 的同样导入，`searchable: 0` 跳过。
- 直播导入 `lives` 中 `type: 0`（或省略）的 M3U 列表，一并带上 `epg`；txt 频道列表与单仓 JSON 不支持。
- Spider 类站点（`csp_*`、`.jar` / `.js` / `.py`、XML 接口、外链 JSON）需要 TVBOX 自身引擎，Node 侧无法执行，会被跳过并如实计入统计。
- 配置中的 `//` 注释、尾随逗号与字符串内未转义换行会自动修正；Base64 / 压缩分享链接与多仓 `urls` 不支持。

**兼容接口目录**

裸数组元素为 `{"name":"...","baseUrl":"..."}` 时按接口目录解析：只导入 `baseUrl`，`enabled: false` 的条目跳过并计数。全部条目都带 `baseUrl` 才按此格式解析，与 `url` 混用会报格式错误。

**通用规则**

按 `url` 去重（先到先得），非 http(s) 地址过滤。点播源必须为公网地址，直播源在 `LIVE_ALLOW_PRIVATE=1` 时可用内网自建地址。设置抽屉的「数据与备份」提供 WebDAV 外部备份，凭据仅随请求转发、不落服务端配置；后台运维模块可一键脱敏导出服务端配置。

</details>

---

## 安全设计

- 密码只保存在服务端环境变量或加密 store 中，前端不持有可重放的站点凭证；会话为 HttpOnly cookie + HMAC 签名，登录接口有 IP 速率限制。
- 所有 `/api/admin/*` 接口经管理员角色守卫，普通受保护接口经登录守卫。
- AI 中转站 Key、NAS / Alist 密码、弹幕源 AppSecret、用户密码哈希仅在服务端 AES-256-GCM 加密存储；返回客户端的接口一律脱敏，导出同样不携带密文。WebDAV 凭据属于用户本机数据，仅随用户请求转发。
- 服务端代发外部请求（代理、搜索详情、订阅拉取、M3U / EPG、弹幕、AI 测活）均经 URL 与 DNS 校验，拒绝内网、回环、链路本地与保留地址（含 IPv4-mapped IPv6）；仅直播流在显式开启时放行。
- 观看历史与进度只保存定位信息（`sourceKey + vodId + episodeIndex`），不写入全集播放 URL；多账号数据按 `profileId` 隔离。

---

## 开发与验收

```bash
npm run typecheck   # shared / api / web 三工作区 tsc --noEmit
npm run lint        # ESLint
npm test            # shared / api / web / tests 四个 Vitest 工程
npm run build       # shared -> api -> web
```

工程约定详见 [AGENTS.md](./AGENTS.md)：

- TypeScript `strict: true` 零错误；除播放器等第三方桥接点外不引入 `any`。
- 全项目严禁任何 Emoji 表情字符，图形符号统一用线性 SVG 图标，由 `tests/no-emoji.test.ts` 守卫。
- 纯逻辑、解析器、SSRF、安全校验与 Store / Sync 变更需附带就近单测，`/api/**` 关键路径尽量覆盖鉴权与错误边界。
- UI 遵循 [DESIGN.md](./DESIGN.md)：语义化 Tailwind token、悬浮玻璃导航、数字 `tabular-nums`、尊重 `prefers-reduced-motion`。

推送 `v*` tag 后，GitHub Actions 会校验 tag 与 `package.json` 版本一致，执行类型检查与单测，并在 amd64 / arm64 runner 上构建推送 GHCR 镜像；详见 `.github/workflows`。

---

<details>
<summary><b>常见问题（点击展开）</b></summary>

**登录提示未设置 PASSWORD**
Docker 部署确认根目录 `.env` 且 Compose 的 `env_file` 生效；本地开发需在 shell 导出 `$env:PASSWORD` 或 `export PASSWORD`。

**采集站 403 或超时，浏览器能开但服务端抓不到**
Node 不继承系统代理，需显式设置 `HTTPS_PROXY` 并把视频 CDN 加入 `NO_PROXY`。走代理时连接层 SSRF 校验不再生效，只配可信代理。

**封面裂图或加载慢**
设置抽屉切换图片代理模式；部署者可用 `DEFAULT_IMAGE_MODE=proxy` 让内置代理优先，Nginx 对 `/api/proxy` 图片请求有边缘缓存。

**内网自建 IPTV 无法播放**
默认被 SSRF 防护拦截，确认安全后设 `LIVE_ALLOW_PRIVATE=1` 放行，仅作用于直播流。

**8080 端口被占用**
改 `.env` 的 `HOST_PORT`，或在宿主机反代 `127.0.0.1:8080`。

**日历日期错位**
容器已固定 `TZ=Asia/Shanghai`，后端按 UTC+8 计算；自建镜像请保留时区设置。

</details>

---

## 文档索引

| 文档                                                                                                | 内容                           |
| --------------------------------------------------------------------------------------------------- | ------------------------------ |
| [DESIGN.md](./DESIGN.md)                                                                             | v5 视觉与交互规范              |
| [AGENTS.md](./AGENTS.md)                                                                             | 工程架构、安全不变量与协作规范 |
| [docs/DEPLOY.md](./docs/DEPLOY.md)                                                                   | 服务器部署指南                 |
| [docs/function/README.md](./docs/function/README.md)                                                 | 全功能规格矩阵与设计稿索引     |
| [docs/function/ROADMAP.md](./docs/function/ROADMAP.md)                                               | 分阶段施工路线图               |
| [docs/function/v4.0-upgrade-plan-and-prompt.md](./docs/function/v4.0-upgrade-plan-and-prompt.md)     | 前后端分离重构总册             |
| [docs/function/v4.1-audit-fix-plan-and-prompt.md](./docs/function/v4.1-audit-fix-plan-and-prompt.md) | 全仓审计与修复总册             |
| [docs/houxu/libretv-audit-and-evolution-plan.md](./docs/houxu/libretv-audit-and-evolution-plan.md)   | 后续审计与演进计划             |
| [docs/sources/README.md](./docs/sources/README.md)                                                   | 采集源实测交付物               |

---

<div align="center">
