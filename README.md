# 习惯打卡 · 日常

一个适配电脑和手机的个人日常网页，整合习惯打卡与健身计划浏览。

## 功能

- **习惯打卡**：月历、每日习惯管理、登录注册、分享，以及 Supabase 跨设备同步。
- **健身计划**：计划卡片列表和训练详情，当前包括居家四分化与四分化训练。
- **响应式布局**：电脑端使用顶部导航，手机端使用底部导航。

## 页面结构

主页在「习惯」和「健身」之间切换。健身页面先展示训练计划卡片，选择计划后进入详情，可查看训练日、热身激活和动作安排。

## 本地预览

在项目目录中双击 `打开本地预览.bat`，或用浏览器打开 `index.html`。建议使用最新版 Chrome 或 Edge。

## 发布到 GitHub Pages

站点发布文件位于 [`deploy-site/`](deploy-site/)。在 GitHub 网页上传时，将本 `README.md` 和下面列出的站点文件放到仓库根目录。两个封面图片要与 HTML、CSS、JS 文件处于同一层级。

发布目录包含以下文件：

- `index.html`
- `capture-theme.css`
- `training-module.css`
- `training-data.js`
- `training-module.js`
- `training-hero.jpg`
- `four-split-training.jpg`
- `.nojekyll`

上传后，在仓库的 **Settings → Pages** 中选择 **Deploy from a branch**，分支选 `main`，目录选 `/(root)`。GitHub Pages 发布完成后，可通过 `https://你的用户名.github.io/仓库名/` 访问。

## Supabase

习惯数据沿用现有 Supabase Auth 和 `public.habit_states` 表。训练计划内容目前保存在前端静态文件中。更新网页文件不需要修改数据库结构，已有云端打卡数据也不会因网页更新而删除。

首次部署或更换站点域名时，请在 Supabase Auth 的 URL 配置中检查 **Site URL** 和 **Redirect URLs**，并添加 GitHub Pages 网站地址。详细部署说明见 [`云同步部署说明.md`](云同步部署说明.md)。

网页中使用的 Supabase anon/publishable key 是面向客户端的公开密钥。不要把 `service_role` key、数据库密码或其他服务器端秘密提交到仓库。

## 主要文件

- `index.html`：网页主体和习惯打卡逻辑。
- `training-data.js`：训练计划内容。
- `training-module.js`：训练页面导航和交互。
- `training-module.css`、`capture-theme.css`：布局与视觉样式。
- `deploy-site/`：可上传至 GitHub Pages 的发布文件。
- `supabase-setup.sql`：习惯数据表结构脚本。
