# 英语能力全景热力图 · 青耘工作室

一张交互式的高中英语能力「覆盖热力图」：179 个知识/技能点，覆盖语音、词汇、语法、听说读写、语用文化、思维学习、应试策略 10 大领域，双线标注「高考必备 / 母语进阶 / 共同核心」。

老师点每个知识点的 **「讲」「练」** 标记覆盖情况（颜色实时变化、本机自动保存）；点 **「📖学案」「📝练习」** 由 AI（DeepSeek）即时生成讲解学案与分层练习方案。

## 在线发布（GitHub Pages）
1. 新建一个 GitHub 仓库（例如 `english-heatmap`），把 `index.html` 上传进去。
2. 打开仓库 **Settings → Pages**，Source 选 `Deploy from a branch`，分支选 `main`、目录 `/ (root)`，保存。
3. 稍等 1–2 分钟，页面会给出网址 `https://<你的用户名>.github.io/english-heatmap/`，其他人访问即可。

> `index.html` 是单文件（logo 已内嵌），直接拖进仓库即可，无需其他文件。

## 使用 AI 生成（DeepSeek）
1. 到 platform.deepseek.com 注册并在 **API keys** 创建一个密钥（`sk-...`）。
2. 打开页面右上角 **「⚙️ AI 设置」**：服务商选 DeepSeek，密钥粘贴进去，保存。
3. 点任意知识点的「📖学案」或「📝练习」，几秒后生成，支持复制 / 下载 .md / 打印 / 重新生成，并自动缓存。

**安全说明**：密钥只保存在使用者本人的浏览器（localStorage），不会上传、不写入代码或仓库。公开发布后，每位使用者填自己的密钥即可，不会泄露你的额度。切勿把密钥写进代码提交到 GitHub。

## 关于跨域(CORS)
若浏览器控制台报 CORS 错误（部分网络/服务商会拦截浏览器直连），用一个免费的 Cloudflare Worker 做代理，然后在「⚙️ AI 设置」里把「接口地址」改成你的 Worker 网址 + `/v1`：

```js
// Cloudflare Worker：把 /v1/* 转发到 DeepSeek，并补上 CORS 头
export default {
  async fetch(request) {
    const url = new URL(request.url);
    if (request.method === "OPTIONS")
      return new Response(null, {headers: cors()});
    const target = "https://api.deepseek.com" + url.pathname + url.search;
    const resp = await fetch(target, {
      method: request.method, headers: request.headers, body: request.body
    });
    const h = new Headers(resp.headers);
    Object.entries(cors()).forEach(([k,v]) => h.set(k,v));
    return new Response(resp.body, {status: resp.status, headers: h});
  }
};
function cors(){return {"Access-Control-Allow-Origin":"*",
 "Access-Control-Allow-Headers":"*","Access-Control-Allow-Methods":"*"};}
```

## 切换其他模型
「⚙️ AI 设置」内置 DeepSeek / 智谱GLM / 通义千问 / Kimi / OpenAI 预设，也可自定义任意 OpenAI 兼容接口。

---
© 青耘工作室 · 长治市青鸟智源学校
