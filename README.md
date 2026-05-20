# 公司员工考勤管理系统

基于 Vue 3 + Vite + Element Plus 的现代化员工考勤管理前端系统。

## 功能

- **首页**：今日签到/签退、实时时钟、员工通知、欢迎语与名言
- **我的考勤**：出勤/请假/迟到统计、考勤记录表格、全部记录弹窗
- **员工通知**：时间线展示通知列表
- **修改密码**：表单校验
- 其他菜单为占位页，可后续扩展

## 运行

```bash
cd attendance-system
npm install
npm run dev
```

浏览器访问 http://localhost:5173

## 构建

```bash
npm run build
npm run preview
```

## 部署到 Render

本项目已包含 [`render.yaml`](./render.yaml)，可按 **静态站点** 一键部署。

### 方式一：Blueprint（推荐）

1. 将代码推送到 GitHub / GitLab
2. 登录 [Render Dashboard](https://dashboard.render.com/)
3. **New** → **Blueprint**，选择仓库
4. 若仓库根目录不是本项目，在 Blueprint 中把 **Root Directory** 设为 `attendance-system`
5. 确认后 Render 会自动执行 `npm install && npm run build`，并发布 `dist` 目录

### 方式二：手动创建 Static Site

1. **New** → **Static Site**，连接仓库
2. 配置：
   - **Root Directory**: `attendance-system`（若在 monorepo 子目录）
   - **Build Command**: `npm install && npm run build`
   - **Publish Directory**: `dist`
3. **Redirects/Rewrites** 添加：`/*` → `/index.html`（200），以支持 Vue Router 历史模式

### 环境变量（可选）

| 变量 | 说明 |
|------|------|
| `NODE_VERSION` | 建议 `20.11.0`（已在 render.yaml 中配置） |

部署完成后访问 Render 提供的 `*.onrender.com` 地址即可。
