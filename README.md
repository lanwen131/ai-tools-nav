# AI工具导航网站部署指南

## 网站介绍
这是一个完整的单文件AI工具导航网站，包含12个精选AI工具，支持搜索和分类筛选功能，具有现代化的毛玻璃效果设计。

## 文件说明
- `index.html` - 完整的AI工具导航网站代码
- `README.md` - 部署指南

## 手动部署到GitHub Pages步骤

### 1. 创建GitHub仓库
1. 登录您的GitHub账号
2. 点击右上角的「+」号，选择「New repository」
3. 填写仓库名称（建议使用 `ai-tools-nav` 或类似名称）
4. 选择「Public」公开仓库
5. 勾选「Add a README file」（可选）
6. 点击「Create repository」创建仓库

### 2. 上传网站文件
1. 进入刚创建的仓库
2. 点击「Add file」按钮，选择「Upload files」
3. 拖拽或选择本地的 `index.html` 文件上传
4. 填写提交信息（如 "Initial commit"）
5. 点击「Commit changes」完成上传

### 3. 启用GitHub Pages
1. 在仓库页面，点击「Settings」选项卡
2. 在左侧菜单中选择「Pages」
3. 在「Source」部分，选择分支为「main」或「master」
4. 选择文件夹为「/root」
5. 点击「Save」保存设置
6. 等待几分钟，GitHub Pages将部署您的网站

### 4. 访问您的网站
- 部署完成后，您将在GitHub Pages设置页面看到网站URL
- 格式通常为：`https://your-github-username.github.io/your-repository-name/`
- 例如：`https://username.github.io/ai-tools-nav/`

## 自定义网站

### 添加新工具
编辑 `index.html` 文件中的 `aiTools` 数组，按照以下格式添加新工具：
```javascript
{
    id: 13,
    name: "工具名称",
    category: "分类名称",
    description: "工具描述",
    url: "工具网址",
    icon: "工具图标（emoji）"
}
```

### 修改样式
可以通过修改CSS变量来自定义网站主题：
```css
:root {
    --primary-color: #4f46e5; /* 主色调 */
    --secondary-color: #7c3aed; /* 辅助色 */
    /* 其他变量... */
}
```

## 功能特性

- ✅ 现代化渐变头部设计
- ✅ 实时搜索功能
- ✅ 分类筛选系统
- ✅ 毛玻璃效果卡片
- ✅ 响应式设计
- ✅ 12个精选AI工具
- ✅ 流畅的动画效果

## 浏览器支持

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 许可证

MIT License