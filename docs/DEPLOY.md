# LibreTV v4.0 服务器部署指南（前后端分离 Docker Compose）

LibreTV v4.0 采用 **Monorepo 前后端分离架构**，生产环境由 3 个容器协同运行：

- `libretv-api`（独立 Node.js + Hono 后端，内部端口 `8081`，持久化挂载 `./data:/app/data`）
- `libretv-web`（纯前端 Next.js 15 Standalone，内部端口 `3000`，不含任何后端路由与密钥）
- `libretv-nginx`（统一入口反向代理，默认暴露宿主 `${HOST_PORT:-8080}`，自动分流 `/api/*` 至后端并关闭 SSE/HLS/AI 流式缓冲）

---

## 一、一键从 Windows 上传并部署

前提：已为目标服务器配置 SSH 公钥登录（推荐 `~/.ssh/id_ed25519`）。

```powershell
.\deploy\upload-deploy.ps1 -ServerHost <服务器IP> -ServerUser root -RemoteDir /opt/libretv
```

脚本会自动排除 `node_modules`、`.next`、`dist`、`.env`、`data`、`.git` 等本地产物，打包上传至 `/opt/libretv` 后自动执行 `deploy/remote-up.sh` 完成容器构建、启动与 `/api/health` 健康验证，且不会覆盖服务器上既有的 `.env` 与 `data/` 数据。

---

## 二、Linux 服务器手工 Docker Compose 部署

```bash
cd /opt/libretv
cp .env.example .env
# 编辑 .env，至少修改 PASSWORD、HOST_PORT 与 PROXY_SECRET
vi .env

mkdir -p data && chown -R 1001:1001 data
docker compose up -d --build
docker compose ps
curl -s http://127.0.0.1:8080/api/health
```

---

## 三、宿主机 Nginx / 宝塔 / 1Panel 绑定域名与 HTTPS

如果宿主机已有 Nginx（占用了 80/443 端口），保持 LibreTV 的 `HOST_PORT=8080`，在宿主机域名站点配置中反代至 `http://127.0.0.1:8080` 即可：

```nginx
server {
  listen 443 ssl http2;
  server_name tv.example.com;

  # ssl_certificate ...;
  # ssl_certificate_key ...;

  client_max_body_size 16m;

  location / {
    proxy_pass http://127.0.0.1:8080;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_buffering off;
    proxy_read_timeout 300s;
  }
}
```

配置完 HTTPS 后，可将 `.env` 中的 `COOKIE_SECURE=true` 取消注释并执行 `docker compose up -d api` 生效。

---

## 四、数据备份与迁移

- 服务端全部加密配置（播放源、AI 中转站池、弹幕源、公告、用户账号、站点配置）均原子持久化在 `/opt/libretv/data/libretv-store.json`。
- 定期备份 `/opt/libretv/data/` 与 `/opt/libretv/.env`（注意：`PROXY_SECRET` 与 `PASSWORD` 参与派生加密密钥，迁移服务器时请与 `data/` 一并迁移）。
