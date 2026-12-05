# 陪玩档案 · 毛酒一

手机里套一层手机 UI 的互动资料页：来电 → 滑动接听 / 忽略来电（闪黑 + 眼睛 + 屏幕故障）→ 陪玩主页。

- 页面：`index.html`（单文件，两张素材图已内嵌，本地双击即可打开）
- 手机宽度 ≤600px 时自动切换为全屏版（去掉手机模型边框）

## 启用在线访问（只需一次）

仓库 Settings → Pages → Build and deployment → Source 选 **GitHub Actions** 并保存，
然后在 Actions 里对 `Deploy to GitHub Pages` 点一次 **Run workflow**。

之后每次 push 到 `main` 都会自动重新发布，地址：https://zhaoyi723.github.io/maojiuyi/
