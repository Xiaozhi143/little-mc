# 小MC 网站部署指南

## 📦 部署文件说明

此文件夹包含完整的静态网站文件，可直接部署到 GitHub Pages。

### 文件结构
```
dist/
├── index.html              # 网站首页
├── favicon.svg            # 网站图标
└── assets/               # 静态资源
    ├── index-B0AERzIe.js  # JavaScript 主文件
    └── index-Cb6h8SqK.css  # CSS 样式文件
```

## 🚀 部署到 GitHub Pages

### 方法1：使用 GitHub 网页上传（最简单）

#### 第一步：创建 gh-pages 分支
1. 打开 GitHub 仓库
2. 点击 **"Branch: main"** 下拉菜单
3. 输入 **"gh-pages"** 创建新分支

#### 第二步：上传文件
1. 进入 **gh-pages** 分支
2. 点击 **"Add file"** → **"Upload files"**
3. 将 dist 文件夹中的**所有文件**拖入上传区域
4. 确保文件结构正确：
   - index.html 在根目录
   - favicon.svg 在根目录
   - assets 文件夹在根目录
5. 点击 **"Commit changes"**

#### 第三步：启用 GitHub Pages
1. 进入仓库 **Settings**
2. 点击左侧 **"Pages"**
3. 设置：
   - **Source**: Deploy from a branch
   - **Branch**: gh-pages / (root)
4. 点击 **Save**

#### 第四步：等待部署
等待 2-3 分钟，然后访问：
```
https://YOUR_USERNAME.github.io/little-mc/
```

---

### 方法2：使用 Git 命令行

如果您熟悉 Git 命令：

```bash
# 1. 克隆仓库
git clone https://github.com/YOUR_USERNAME/little-mc.git
cd little-mc

# 2. 创建 gh-pages 分支
git checkout --orphan gh-pages

# 3. 删除所有文件（保留 .git）
git rm -rf .

# 4. 将 dist 文件夹中的所有文件复制到当前目录
# （手动复制粘贴，或者使用命令）
cp -r ../dist/* .

# 5. 提交并推送
git add .
git commit -m "Deploy to GitHub Pages"
git push origin gh-pages
```

---

## 🔧 验证部署成功

1. 访问 `https://YOUR_USERNAME.github.io/little-mc/`
2. 打开浏览器开发者工具（F12）
3. 检查 Console 没有错误
4. 确认页面正常显示

## ⚠️ 注意事项

- 确保仓库是 **Public**（公开的）
- GitHub Pages 不会执行服务端代码（静态网站）
- 网站更新后，可能需要清除浏览器缓存（Ctrl+Shift+R）

## 🎉 完成！

按照以上步骤操作后，您的网站就会上线了！

如有问题，请查看 GitHub 仓库的 Actions 标签页查看部署日志。
