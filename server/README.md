# maccy-relay

零存储、端到端加密无感知的 Cloudflare 中继服务器(Worker + Durable Object)。

## 开发
- `npm install`
- `npm run dev`     # 本地 wrangler dev
- `npm test`        # vitest(workerd 内运行)
- `npm run gen:vectors`  # 重新生成 test-vectors/vectors.json

## 部署到你自己的自定义域名

> 下文用 `clip.example.com` 作占位符,替换成**你自己的**中继域名(其 zone 需托管在同一 Cloudflare 账户)。

1. `npx wrangler login`(登录托管你的域名的 Cloudflare 账户)
2. `npm run deploy`
3. Cloudflare Dashboard → Workers → maccy-relay → Settings → Domains & Routes
   → Add Custom Domain → 输入 `clip.example.com`(该域名已托管在本账户,自动签发证书)
   （或改用 `wrangler.toml` 里注释的 `[[routes]]` 模板,填入你的域名后再部署）
4. 验证:`wss://clip.example.com/ws?rid=<64hex>` 可建立 WebSocket。

## 契约
本服务器实现《协议与服务器规范》。它只按 routing_id 广播密文信封,
不存储、不解密、不记录消息内容。加解密对齐基准见 `test-vectors/vectors.json`。
