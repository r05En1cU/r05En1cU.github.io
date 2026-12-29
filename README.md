# r05en.lol 个人主页

纯静态单文件个人主页，适配 GitHub Pages 托管与 `r05en.lol` 自定义域名。

## 目录内容

- `index.html` — 主页面（全部可编辑内容集中在底部的 `SITE_DATA`）
- `avatar.jpg` — 首页头像
- `CNAME` — GitHub Pages 自定义域名配置（`r05en.lol`）
- `.nojekyll` — 禁用 Jekyll，直接原样发布静态文件

## 部署到 GitHub Pages

1. 在 GitHub 新建仓库（例如 `r05en.lol`）。
2. 在本目录执行：
   ```powershell
   git init
   git add .
   git commit -m "init r05en.lol"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/<仓库名>.git
   git push -u origin main
   ```
3. 打开仓库 **Settings → Pages**：
   - Source 选择 **Deploy from a branch**
   - Branch 选择 **main** / **/(root)**，点击 **Save**
   - Custom domain 填写 `r05en.lol`（仓库里有 `CNAME` 文件会自动识别）并勾选 **Enforce HTTPS**

## DNS 解析设置（在你的域名控制台添加）

如果直接使用根域名 `r05en.lol`，添加以下 4 条 `A` 记录（主机记录填 `@`）：

- `185.199.108.153`
- `185.199.109.153`
- `185.199.110.153`
- `185.199.111.153`

可选：再加一条 `www` 的 `CNAME` 记录，指向 `<你的用户名>.github.io`。

## 配置匿名留言转发（不在前端暴露邮箱）

1. 在 [Formspree](https://formspree.io) 免费创建表单并绑定接收邮箱（或使用 FormSubmit 激活后返回的随机 hash 接口）。
2. 复制生成的随机地址（例如 `https://formspree.io/f/xxxxxxx`）。
3. 打开 `index.html`，填进 `SITE_DATA.formEndpoint` 并重新推送到 GitHub 即可生效。

## 本地预览

```powershell
python -m http.server 8000
```

浏览器访问 `http://localhost:8000`。
