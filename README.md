# manian.zcfi.cn

2027 丁未羊年 · 各大平台春节活动一站式导航（纯静态站点，GitHub Pages 部署）。

- 前台：`index.html`（活动汇总）、`activity.html`（活动详情，参数 `?id=xxx`）
- 后台：`admin/index.html`（统一登录），登录后可在顶栏切换 5 个板块：仪表盘 / 活动管理 / 内容管理 / 网站配置 / 数据备份

## 数据来源

站点全部内容来自 GitHub Gist（`manian-index.json`），后台通过 GitHub API 读写；不再把活动内容写死在页面里。

## 后台说明

- 统一登录：只在 `admin/index.html` 校验一次 Token，会话写入 sessionStorage（有效期 2 小时，随操作滑动续期）
- 统一外壳：`admin/assets/js/admin-core.js` 负责鉴权、顶栏板块导航、Token 更换/退出、API 请求与提示；`admin/assets/css/admin-shell.css` 提供公共样式
- 各模块页通过 `<body data-admin-module="xxx">` 声明所属板块，未登录/会话过期会自动跳回登录页，并在登录后返回原页面
