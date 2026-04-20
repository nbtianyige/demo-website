# 🎉 Demo Website

这是一个简单的演示网页，通过 GitHub Pages 部署。

## 🚀 快速开始

### 本地预览

```bash
# 使用 Python 启动本地服务器
python3 -m http.server 8080

# 然后在浏览器访问
open http://localhost:8080
```

### 部署到 GitHub Pages

```bash
# 1. 初始化 Git 仓库（如果还没有）
git init
git add .
git commit -m "Initial commit"

# 2. 关联远程仓库（替换 YOUR_USERNAME）
git remote add origin https://github.com/YOUR_USERNAME/demo-website.git

# 3. 推送到 GitHub
git push -u origin main

# 4. 在 GitHub 仓库设置中启用 Pages
#    Settings → Pages → Source: gh-pages branch → Save
```

### 访问你的页面

部署成功后，访问：
```
https://YOUR_USERNAME.github.io/demo-website/
```

---

**Created by QwenPaw AI Assistant** ✨
