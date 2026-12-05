# workers-notes

Cloudflare Workers 部署笔记：记录过去实际部署 Cloudflare Workers 时的做法、踩过的坑和排障思路，方便以后照着复用。

## 这个仓库是干什么的

- 整理 Workers 从本地开发到上线的一整套流程：`wrangler` 初始化、部署、自定义域名绑定。
- 记下环境变量与密钥的管理方式：只记做法和注意事项，**不写任何真实密钥、token 或密码**。
- 沉淀排障清单：部署失败、域名不生效、缓存异常等常见问题先查什么、再查什么。

## 内容规划

- `README.md`（本文件）：用途说明与目录。
- `NOTES.md`（待补充）：部署步骤、命令与排障记录。

## 安全提醒

- 密钥、token 一律走 Cloudflare 后台或 `wrangler secret` 管理，不要写进仓库。
- 公开仓库里的示例配置一律用占位符（如 `YOUR_API_TOKEN`），不要贴真实值。
