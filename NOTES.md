# Cloudflare Workers 部署笔记

记录过去实际部署 Cloudflare Workers 时的做法、命令和踩过的坑。
示例配置一律用占位符，**不要把真实密钥、token 或密码写进仓库**。

## 1. 本地初始化

```bash
# 新建一个 Worker 项目（按提示选模板，一般选 Hello World 即可）
npx wrangler init my-worker

# 进入项目目录，先在本地跑起来
cd my-worker
npx wrangler dev
```

本地开发默认跑在 `http://localhost:8787`，改代码自动热更新。
先在本地把接口调通再部署，别把调试留在生产环境做。

## 2. 部署到 Cloudflare

```bash
# 第一次部署前先登录（浏览器里点一下授权）
npx wrangler login

# 部署
npx wrangler deploy
```

部署成功后会给一个 `*.workers.dev` 的地址，先用这个地址验一遍：
能正常返回、响应头没问题，再往下绑自己的域名。

检查部署版本：

```bash
# 看当前部署了哪些版本
npx wrangler deployments list
```

## 3. 自定义域名与路由

生产不要长期用 `workers.dev` 子域名，绑自己的域名：

1. 域名先托管到 Cloudflare（DNS 由 Cloudflare 接管）。
2. 在 Worker 的 Settings → Triggers → Custom Domains 里添加域名，
   例如 `api.example.com`。
3. 也可以在 `wrangler.toml` 里用 routes 声明：

```toml
name = "my-worker"
main = "src/index.ts"
compatibility_date = "2025-01-01"

routes = [
  { pattern = "api.example.com", custom_domain = true },
  { pattern = "example.com/api/*", zone_name = "example.com" }
]
```

注意：

- 一个 Worker 可以绑多个路由，但同一个 pattern 不要被两个 Worker 抢。
- 域名刚切 DNS 过来时可能有几分钟不生效，先等 DNS 传播，别急着改配置。
- 如果同时用了 Cloudflare Tunnel（cloudflared）把内网服务挂到子域名，
  注意 Tunnel 的 DNS 记录和 Worker 的路由不要撞到同一个子域名上。

## 4. 环境变量与密钥

公开的、可以写进仓库的配置放 `wrangler.toml` 的 `[vars]`：

```toml
[vars]
ENVIRONMENT = "production"
```

**密钥、token 一律不要写进仓库**，用 `wrangler secret` 管理：

```bash
# 交互式输入密钥值，输完即加密保存，仓库里看不到明文
npx wrangler secret put MY_API_TOKEN

# 列出已设置的密钥名（只显示名字，不显示值）
npx wrangler secret list
```

代码里这样读：

```js
export default {
  async fetch(request, env) {
    const token = env.MY_API_TOKEN; // 不要 console.log 打印它
    // ...
  }
}
```

实操教训：API token 的权限要按最小原则给。之前有一次 token 只给了
部分权限，部署时报权限不足（比如缺 Tunnel 编辑或 DNS 写权限），
查了半天才发现是 token 权限清单的问题——**先在 Cloudflare 后台
核对 token 的权限范围，再怀疑代码**。缓存清除（Cache Purge）这类
权限如果没给 token，API 清缓存会直接失败，只能去后台手动 Purge，
这不是代码 bug。

## 5. 排障清单

按顺序排查，别跳步：

### 部署失败

- 先看 `npx wrangler deploy` 的报错原文，多数是配置问题。
- `wrangler.toml` 里 `compatibility_date` 太旧会警告，更新到最近日期。
- 依赖里如果有 Node 专属 API（如 `fs`、`child_process`），Workers
  运行时没有，先找 Web 标准替代品。

### 返回 1101 / 1102（Worker 抛错）

- 去 Cloudflare 后台 Worker → Logs 看实时日志，`wrangler tail`
  也能看：

```bash
npx wrangler tail
```

- 常见原因：读了没设置的 secret（`env.XXX` 是 `undefined`）、
  上游地址拼错、JSON 解析了非 JSON 响应。先在日志里确认是哪一行。

### 域名不生效 / 打不开

- 确认 DNS 记录存在且指向正确（`dig api.example.com` 看解析结果）。
- 确认路由 pattern 写对了，`example.com/api/*` 不会匹配
  `example.com/api`（末尾缺 `/` 的情况）。
- 如果前面还套了一层代理或 Tunnel，先绕过它直接访问
  `*.workers.dev` 地址，定位是 Worker 的问题还是链路的问题。

### 返回了旧内容 / 白屏

- Worker 本身不缓存响应，旧内容多半是浏览器缓存或 Cloudflare
  边缘缓存。先换无痕窗口或 `curl` 验证。
- 如果是代理层面的问题：之前遇到过一次白屏，是因为反向代理
  转发时保留了上游的 `content-encoding` 头，浏览器解压失败。
  修法是代理向上游去掉 `accept-encoding`、向下游去掉
  `content-encoding` 和 `content-length`，改完要用浏览器或
  `curl --compressed` 验，普通 `curl` 看不出来。
- 坏响应可能被 Cloudflare 缓存几小时，确认修好后去后台
  Purge Cache 清掉（需要 token 有 Cache Purge 权限，没有就手动操作）。

### 跨域（CORS）报错

- 浏览器报 CORS 时，先确认是 Worker 没返回 `Access-Control-Allow-Origin`，
  还是预检请求（OPTIONS）没处理。在 `fetch` 入口处统一处理 OPTIONS：

```js
if (request.method === "OPTIONS") {
  return new Response(null, {
    headers: {
      "Access-Control-Allow-Origin": "*",
      "Access-Control-Allow-Methods": "GET, POST, OPTIONS",
      "Access-Control-Allow-Headers": "Content-Type, Authorization"
    }
  });
}
```

## 6. 上线前检查表

- [ ] `wrangler dev` 本地跑通，接口返回符合预期
- [ ] `wrangler deploy` 成功，`*.workers.dev` 地址能访问
- [ ] 自定义域名已绑定，`dig` 解析正确
- [ ] secret 已用 `wrangler secret put` 设置，代码里没有明文密钥
- [ ] 浏览器无痕窗口 + `curl --compressed` 各验一遍
- [ ] `wrangler tail` 看一眼日志，没有报错
- [ ] 坏响应被缓存过的话，去后台 Purge 一次缓存

## 安全提醒

- 任何真实密钥、token、密码都不进仓库、不进聊天记录。
- 公开仓库的示例一律用 `YOUR_API_TOKEN` 这类占位符。
- token 权限定期复查，不用的权限及时收掉。
