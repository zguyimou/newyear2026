# 新年祝福网页在线部署指南

本指南将帮助您将新年祝福网页部署到在线服务器，实现跨网络分享。部署后，任何人在任何网络环境下都可以通过二维码访问您的祝福页面。

## 部署选项

### 1. GitHub Pages (推荐)

GitHub Pages 是 GitHub 提供的免费静态网站托管服务，非常适合部署简单的 HTML/CSS/JavaScript 项目。

**部署步骤：**

1. **创建 GitHub 仓库**
   - 登录 GitHub，点击右上角 "+" 号，选择 "New repository"
   - 仓库名称建议使用 `new-year-wishes` 或类似名称
   - 选择 "Public" 公开仓库
   - 点击 "Create repository"

2. **上传文件到仓库**
   - 进入刚创建的仓库，点击 "Upload files"
   - 选择所有新年祝福相关文件（.html 文件）
   - 点击 "Commit changes"

3. **启用 GitHub Pages**
   - 进入仓库 "Settings" 页面
   - 点击左侧 "Pages" 选项
   - 在 "Source" 部分，选择 "main" 分支，点击 "Save"
   - 稍等几分钟，您的网站将部署完成，访问地址会显示在页面上（通常是 `https://yourusername.github.io/new-year-wishes/`）

### 2. Vercel

Vercel 是一个现代化的静态网站托管平台，支持自动部署和自定义域名。

**部署步骤：**

1. **创建 Vercel 账号**
   - 访问 [Vercel](https://vercel.com/)，使用 GitHub 账号登录

2. **导入项目**
   - 点击 "New Project"
   - 选择 "Import Git Repository"
   - 连接您的 GitHub 仓库，选择刚创建的新年祝福仓库
   - 点击 "Import"

3. **配置部署**
   - 保持默认配置，点击 "Deploy"
   - 部署完成后，您将获得一个 Vercel 提供的免费域名（如 `https://new-year-wishes.vercel.app/`）

### 3. Netlify

Netlify 是另一个流行的静态网站托管平台，提供免费的基础服务。

**部署步骤：**

1. **创建 Netlify 账号**
   - 访问 [Netlify](https://www.netlify.com/)，使用 GitHub 账号登录

2. **部署网站**
   - 点击 "New site from Git"
   - 选择 "GitHub"，连接您的仓库
   - 配置构建设置（保持默认即可）
   - 点击 "Deploy site"
   - 部署完成后，您将获得一个 Netlify 提供的免费域名

## 测试部署

部署完成后，您可以通过以下步骤测试：

1. 访问部署后的网站 URL（如 `https://yourusername.github.io/new-year-wishes/`）
2. 选择关系类型，输入姓名，点击下一步
3. 点击 "生成二维码" 按钮
4. 使用手机扫描生成的二维码
5. 确认手机可以正常访问祝福页面

## 分享祝福

部署完成后，您可以：

1. 直接分享二维码给亲朋好友
2. 复制生成的 URL 分享
3. 分享部署后的主页面 URL，让他人自己创建祝福

## 自定义域名（可选）

如果您拥有自己的域名，可以将其绑定到部署的网站上。具体步骤请参考各平台的文档：

- [GitHub Pages 自定义域名](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)
- [Vercel 自定义域名](https://vercel.com/docs/concepts/projects/domains)
- [Netlify 自定义域名](https://docs.netlify.com/domains-https/custom-domains/)

## 常见问题

### 1. 二维码扫描后无法访问

- 检查部署是否成功，确保网站可以通过浏览器正常访问
- 检查二维码生成的 URL 是否正确
- 确保手机网络连接正常

### 2. 部署后页面样式异常

- 检查文件上传是否完整
- 确保所有 HTML 文件都已上传到根目录
- 检查浏览器控制台是否有报错信息

### 3. 如何更新内容

- 直接在 GitHub 仓库中修改文件并提交
- 或在本地修改后，通过 Git 推送到仓库
- 部署平台会自动重新部署网站（通常需要几分钟）

## 最佳实践

- 定期更新祝福内容，保持新鲜感
- 分享前先测试二维码和链接是否正常工作
- 考虑添加自定义域名，让链接更易记
- 可以在社交媒体上分享您的祝福网站

祝您部署顺利，新年快乐！🎊
