# Render 部署排错（404 / 构建失败）

## 你遇到的错误

```
Failed to resolve /src/main.js from .../src/index.html
```

**原因**：Render 里 **Root Directory（根目录）** 填成了 `src`，或 GitHub 仓库结构不对。  
Vite 要求 `index.html` 和 `package.json` 在同一层（项目根目录）。

正确结构：

```
attendance-system/          ← Root Directory 指向这里（或留空）
├── index.html              ← 必须在根目录，不要在 src 里
├── package.json
├── vite.config.js
├── render.yaml
├── public/
└── src/
    └── main.js
```

---

## 在 Render 里逐步修改（必做）

### 1. 打开服务设置

1. 登录 https://dashboard.render.com  
2. 点击服务 **attendance-system-ooir**  
3. 左侧 **Settings**

### 2. 修改 Root Directory

找到 **Root Directory**：

- **Static Site**：留空（不要填 `src`）  
- 若代码在子文件夹：只填 `attendance-system`（且该文件夹内含 `package.json`）

点 **Save Changes**。

### 3. 修改构建配置

**Static Site（推荐）**

| 项 | 值 |
|----|-----|
| Build Command | `npm install && npm run build` |
| Publish Directory | `dist` |

**Web Service + Node（若你用的是这种）**

| 项 | 值 |
|----|-----|
| Build Command | `npm install && npm run build` |
| Start Command | `npm start` |

### 4. SPA 路由（避免刷新 404）

**Redirects / Rewrites** 添加：

- Source: `/*`  
- Destination: `/index.html`  
- Action: **Rewrite**

### 5. 重新部署

**Manual Deploy** → **Deploy latest commit**

日志应出现 `Build successful`，状态变为 **Live**。

---

## 本地先验证再推送

```powershell
cd C:\Users\86159\.cursor\projects\empty-window\attendance-system
npm install
npm run build
```

确认生成 `dist\index.html` 后：

```powershell
git add .
git commit -m "fix: Render 部署路径与配置"
git push
```

---

## 检查 GitHub 仓库

打开 https://github.com/kzj1108/attendance-system  

根目录应直接看到：`index.html`、`package.json`、`src` 文件夹。  
若 `index.html` 在 `src` 里面，请移到根目录再 push。
